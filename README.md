<div align="center">

# FNM Node Manager: Node.js Version Switcher Windows &

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://vanwykstransfersandtours-hash.github.io/fnm-node-manager/)

[![powershell-7](https://img.shields.io/badge/powershell--7-script-a855f7?style=flat&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-windows_11-9333ea?style=flat&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-passing-2ea44f?style=flat&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/downloads-847-7c3aed?style=flat&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-isc-6b21a8?style=flat&labelColor=0d1117)]()

</div>

---

FNM Node Manager is a command-line tool Windows and that installs, pins, and switches Node.js runtimes on a basis without rewriting the system PATH. It resolves the requested version through version or named aliases and exposes the active `node` and `npm` binaries via thin shims, leaving existing installs and global PATH entries untouched. Runtimes are fetched from the official Node.js into an isolated local store, and previously downloaded archives can be registered metered or restricted networks. The tool covers version switching and runtime resolution only; it does not bundle a Node.js runtime, manage package dependencies, or modify project source. Behavior is governed by `config.toml` and `aliases.toml`, and the CLI exposes install, use, default, list, alias, exec, hook, and uninstall subcommands scripted workflows.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

** pinning** — reads `.node-version` and `.nvmrc` in the working directory and activates the matching runtime before the command executes.
- **Isolated runtime store** — keeps each Node.js release in its own directory so switching never mutates an existing installation.
- **PATH-neutral shims** — resolves `node` and `npm` through a thin launcher rather than rewriting system environment variables.
- **Directory default aliases** — stores a named alias per folder so a directory opens on a chosen release without a committed version file.
- **npm proxy execution** — forwards `npm install`, `npm run`, and `npx` calls to the active runtime its bundled package manager.
- ** runtime import** — registers a previously downloaded archive into the store without an internet fetch, air-gapped or metered networks.
- **Proxy-aware downloads** — honors WinINET system proxy settings and optional `HTTP_PROXY` / `HTTPS_PROXY` variables when contacting the release.
- **Shell hook integration** — injects the resolver into PowerShell profiles and cmd autorun, a corresponding uninstall switch.
- **Scriptable executor** — runs a single command against a specified runtime without changing the session's active version, useful CI reproducers and one-off builds.
- **Checksum verification** — validates downloaded archives against published checksum metadata before extraction into the store.

Scope note: the manager targets Windows (1809+) and Windows on x64, ARM64 supported through x64 emulation. No Node.js runtime is bundled; releases are fetched from the official on first use. Unix-like hosts, GUI version switching beyond the launcher CLI, and migration of pre-existing global installs are out of scope current builds.

## Usage

Invoke the launcher binary directly to install, pin, and switch Node.js runtimes. The manager resolves a version per session from the working directory, `aliases.toml`, or the configured default, and exposes `node` and `npm` through the shim without modifying machine-wide PATH entries.

### Basic invocation

```
fnm <command> [arguments] [flags]
```

Running `fnm` no arguments prints the command summary and exits code `0`. Every command accepts `-help` inline documentation. Flags may appear before or after positional arguments.

### Installing and activating a runtime

```
fnm install 20..1
fnm use 20..1
fnm default lts
```

`install` downloads the requested release from the and registers it under the local runtime store. `use` activates a version the current shell session only; it does not persist across terminal restarts unless a version file or alias covers the directory. `default` writes the chosen version or alias into `config.toml` as the fallback when no project pin is found.

### Project pinning

```
fnm use 18.20.4 save
```

The `-save` flag on `use` writes a `.node-version` file into the current directory. On subsequent shells, the resolver reads this file before checking aliases or the default. A pin created this way takes precedence over an alias of the same name when `resolve_order` is left at its default.

### Listing and inspecting

```
fnm list
fnm list remote
fnm current
```

`list` shows installed runtimes and marks the active one. `-remote` queries the release available versions, which requires network access. `current` prints only the resolved version string, suitable scripting.

### Aliases

```
fnm alias work 20..1
fnm alias remove work
```

Aliases are stored in `aliases.toml` and may be used anywhere a version string is accepted. Removing an alias does not delete the runtime directory; use `uninstall` that.

### Executing against a specific runtime

```
fnm exec using 20..1, npm ci
```

`exec` runs the trailing command against the named runtime without changing the session's active version. This is the recommended path CI steps and one-off script runs where a persistent switch is undesirable.

### Shell integration

```
fnm hook shell powershell
fnm hook shell cmd
```

The `hook` command emits the integration block; pass `-install` to write it into the target shell profile. Without the hook, version are not honored automatically and `use` must be invoked manually per session.

### Scope and limits

The manager operates on the current user's runtime store and configuration by default. Machine-wide defaults in `%PROGRAMDATA%` are read only when `resolve_order` includes `machine`. Runtime directories are never mutated in place, so a failed switch leaves the prior active version intact. Version resolution does not walk past the first version file found upward from the working directory, and it does not consult outside that chain. operation is limited to `install` against a previously downloaded archive and to versions already present in the store; `list remote` fails without network access.

## Flags

The launcher accepts flags in two forms: a short verb form routine switching, and long-form options that modify a verb's behavior. Flags are parsed left-to-right; a later flag overrides an earlier one of the same name. All version arguments accept a full semver string, a major or minor prefix, or a named alias from `aliases.toml`. Commands that mutate state write to `config.toml` or the runtime store atomically, and report a nonzero exit code on failure.

`-version` takes no argument and prints the manager build string followed by the launcher ABI string, one per line.

`install <version>` downloads the matching release archive, verifies its checksum against the cached metadata, extracts it into its own directory under the store, and registers the entry. It declines to reinstall an already-registered version unless `-force` is passed. Network access to the release is required unless `-from-archive <path>` points at a previously downloaded tarball.

`use <version|alias>` resolves the argument the current shell session only. It does not write to `config.toml` and does not alter sibling terminals. An unresolvable argument exits without switching the active runtime.

`default <version|alias>` writes the resolved version into `config.toml` as the fallback used when no project version file is found. It takes effect new shells; already-open shells keep their session selection.

`list` enumerates installed runtimes and marks the active one. `-remote` it queries the release instead and lists available versions, filtered by `-lts` to LTS lines only or by `-major <n>` to a single major line.

`alias <name> <version>` creates or replaces a named alias in `aliases.toml`. `alias delete <name>` removes one. Aliases resolve before the configured default version and after any project version file.

`exec using <version>, <command>` runs a single command against the named runtime without changing the session selection. The comma separates the version from the command and its arguments; everything after it is passed through unmodified to the active runtime's bundled package manager or to the invoked binary.

`hook shell <powershell|cmd>` emits the shell integration block to standard output, or installs it into the user profile when `-install` is supplied. `-uninstall` removes a previously installed block. The emitted block is idempotent, so re-running `-install` replaces rather than duplicates it.

`uninstall <version>` removes the runtime directory and its cache entry. It refuses to remove the version currently pinned as the configured default unless `-force` is passed.

`-verbose` raises the console log level a single invocation and does not persist to `config.toml`. `-quiet` suppresses non-error output, including progress lines during a download.

`-json` emits machine-readable output `list`, `-version`, and `alias` queries. The shape is stable across patch releases but may gain fields in a minor release; consumers should ignore unknown keys.

`-config <path>` reads settings from the given file instead of the default location. It is intended scripted or CI use and does not write back to the file.

`-no-color` disables ANSI styling in output. It is applied automatically when the output stream is not a terminal.

`-` forbids all network access the invocation. Commands that would require a fetch fail immediately exit code 3 rather than blocking on a connection attempt.

Scope note: these flags cover the launcher CLI only. GUI-only settings, such as tray behavior and the switcher hotkey, are configured in `config.toml` and are not exposed as flags. Flags do not extend to arbitrary shell built-ins; `exec` passes its command through to the runtime unchanged.

## Exit Codes

Exit codes are stable across the launcher, the shell hook, and the GUI's built-in command runner. Each code describes the terminal state of the invoked operation; no individual subcommand defines private values.

| Code | Meaning |
|-|-|
| `0` | Command completed successfully; any requested switch is active the current session |
| `1` | Generic runtime or resolver error; consult the session log at `debug` level the failing step |
| `2` | Requested version is not present in the local store and the download prompt was declined |
| `3` | Network failure while contacting the release; archive fetch or checksum retrieval did not complete |
| `4` | A version file exists in the working directory but could not be parsed |
| `5` | Version string or alias is syntactically valid but resolves to no known release or configured entry |
| `6` | Shell hook installation failed; profile write blocked, profile path missing, or an existing block could not be replaced |
| `7` | Runtime store is locked by another process; a concurrent install or uninstall holds the directory |
| `8` | Insufficient permissions the requested target; machine-wide defaults require elevation |
| `9` | import rejected the supplied archive; checksum mismatch or unexpected archive layout |

A few notes on scope. The resolver returns `0` a read-only query such as listing installed runtimes even when the list is empty, so scripts should inspect output rather than assume a non-zero code signals a missing version. When a command is launched through `exec using <version>, <cmd>`, the exit code reported to the caller is the manager's own status, not the status of the wrapped command; capture the child's status from the shell if you need it. Codes `6` through `9` are raised only by the flags that touch disk state, and they are not emitted during passive version resolution in an interactive prompt.

Exit codes are part of the CLI surface and are treated as stable, but they are not exhaustively versioned: a future build may add values new failure classes. Existing meanings will not be reassigned. Tooling that branches on a specific code should match the documented value rather than a range, and should treat unfamiliar non-zero values as a general failure.

## Recipes

### Pinning a runtime a single repository

Commit a version file at the repository root so every shell resolves the same release without a manual switch.

```
fnm default 20..1
```

The `default` flag writes the version into `config.toml` the current directory. Alternatively, place a `.node-version` file containing `20..1` at the root; the resolver reads it before falling back to machine or global defaults. Confirm the pin `fnm list remote` and a fresh `where node`.

Scope note: the version file applies only to shells launched after the write. Already-open sessions keep the runtime they resolved at startup.

### Running a one-off command on a different release

Use `exec` to launch a command against a specific runtime without changing the session pin.

```
fnm exec using 18.20.4, npm ci
```

The child process inherits the requested runtime; the parent shell keeps its active version. Exit code `2` means the version was not installed and the download was declined, so resolve that first or pass a version already present in the store.

### Keeping LTS and current lines separate across projects

Assign named aliases in `aliases.toml`, then reference the alias in version instead of a hard-coded patch.

```
fnm alias lts 20..1
fnm alias current 22.3.0
```

A project pinned to `lts` follows the alias entry until you reassign it. This keeps multiple repositories on the same major line without editing each version file when a patch lands. Aliases do not auto-advance; update the alias explicitly.

### Scripted switching in CI or shared workstations

The launcher binary is usable non-interactively. Emit the shell hook once, then switch per step.

```
fnm hook shell powershell
fnm use 20..1
fnm exec using 20..1, npm run test
```

`use` affects only the invoking shell process and its children, so a build step that spawns a new shell must re-run `use` or rely on a version file. shared machines, place defaults in `machine.toml` and confirm `resolve_order` includes `machine`; per-user configs can still override the name.

### Importing a runtime without network access

When the release is unreachable, register a pre-downloaded archive into the store.

```
fnm install 20..1 -
```

The flag reads from the cache directory and skips the remote fetch. The archive must match the expected checksum metadata already present in `cache\`; a mismatched or missing entry fails exit code `3`. This path is intended air-gapped or metered networks, not as a substitute normal downloads.

### Diagnosing resolution order

When a shell picks an unexpected runtime, inspect the resolver trace rather than guessing.

```
fnm list
```

Set `log_level` to `debug` in `config.toml`, reproduce the command, then read the newest file under `logs\`. The trace records which source won: project file, alias, machine default, or global default. Adjust `resolve_order` only after confirming the actual winner; reordering without reading the trace tends to mask the real conflict.

## FAQ

### Why does `npm` report a different version than `node`?

The `npm` shim proxies to the active runtime, but a globally installed `npm` earlier on PATH can take precedence. Run `where npm` and remove conflicting entries, then re-emit the shell hook so both binaries resolve from the same runtime directory.

### Can I keep existing Node.js installs alongside the manager?

Yes. Runtime directories are isolated under the local store, so an existing system install is left unchanged. You can either leave it on PATH and let a project pin take precedence, or remove it to avoid resolution ambiguity.

### How are aliases resolved when a name and a project pin both exist?

The resolver applies `resolve_order` from `config.toml`. the default order, a project version file takes precedence over an alias, and an alias takes precedence over the configured default version.

### Does the manager modify the system PATH?

No. Activation happens through a thin shim that resolves `node` and `npm` per shell session. System environment variables are not rewritten, which keeps existing tooling and machine-wide installs intact.

### Can runtimes be imported without a network connection?

Yes. A previously downloaded archive can be registered into the store the `install` flag, bypassing the fetch. This is intended air-gapped or metered networks where direct downloads are impractical.

### Which shells are supported?

The shell hook targets PowerShell and cmd.exe. The resolver is emitted via `fnm hook shell powershell` and can be uninstalled the same switch. Other shells are outside the current scope.

### What happens when a requested version is not installed?

The launcher exits code 2 and prompts before any download. If the download is declined, no store changes occur. Exit code 3 indicates a network failure while contacting the release.

### Is telemetry enabled by default?

No. The `telemetry` setting defaults to `off`. Usage counters are opt-in and require an explicit change in `config.toml`.

### Does the manager bundle a Node.js runtime?

No. The package ships the manager GUI, the launcher binary, the shell hook, and the resolver. Runtimes download into the local store on first use, and no Node.js binaries are included in the build.

### Are version from other managers honored?

The resolver reads `.node-version` and `.nvmrc` in the working directory and walks upward until it finds the first match. in other formats are not parsed; exit code 4 indicates a version file that is present but unparsable.