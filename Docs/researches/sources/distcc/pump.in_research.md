# Research: sources/distcc/pump.in

## Purpose
`pump.in` is the configured shell wrapper for distcc pump mode. It starts and stops the Python include server, probes or validates the host list, exports the environment that pump-aware `distcc` clients need, and optionally runs a build command inside that prepared environment.

## Important APIs/Data Structures
- `CheckUsage()`: prints the user-facing help and documents pump-specific environment variables.
- `Initialize()`: resolves the distcc binary location and derives the include-server path relative to the installed layout or build tree.
- `StartIncludeServer()`: creates a temporary socket directory, launches `include_server.py`, validates the socket, and exports `INCLUDE_SERVER_PORT`.
- `AvailableHosts()` and `ExportDISTCC_HOSTS()`: run `lsdistcc`, then append `,cpp,lzo` or `,lzo` features to the discovered hosts.
- `ShutDown()`: reports discrepancy counts, terminates the include server, replays captured stdout/stderr, and removes temporary files.
- Temporary state is carried in shell globals such as `socket_dir`, `include_server_pid`, `available_hosts_file`, and `DISTCC_LOCATION`.

## Control Flow
`Main()` handles three modes. `--startup` starts the include server, determines hosts, prints shell `export` commands, and exits. `--shutdown` reconstructs state from environment variables and tears the include server down. The default mode announces the chosen installation, starts the include server, prepares `DISTCC_HOSTS` and `PATH`, runs the requested build command, and relies on the `EXIT` trap to call `ShutDown()`.

## Dependencies
The script depends on configure substitutions (`@PYTHON@`, `@srcdir@`, `@sysconfdir@`), the distcc client binary, `lsdistcc`, the Python include server, and common Unix tools such as `mktemp`, `readlink`, `sed`, `ps`, `kill`, `wc`, and `grep`.

## Integration Points
The key integration contract is environment-based. It exports `INCLUDE_SERVER_PORT` for pump-enabled clients, may synthesize `DISTCC_HOSTS`, adjusts `PATH` so the intended distcc binary is used, and shares the discrepancy-counter convention with `sources/distcc/src/compile.c`. The startup and shutdown modes are designed for `eval \`pump --startup\`` shells and higher-level build tooling.

## Risks
The script relies on shell and utility behavior that is only partially portable; comments already note special handling for Solaris `test` and GNU `sleep`. The discrepancy threshold must stay synchronized with `compile.c`. Host discovery and include-server startup happen partly in parallel, so failures can degrade into plain distcc mode rather than hard-stop. There are also path-layout assumptions about installed versus in-tree execution.

## Test/Build Signals
Build-time signal is successful `configure` substitution plus install-time rewriting of the `include_server` line. Runtime signals include creation of the include-server socket, successful `distcc --show-hosts` or `lsdistcc` output, the exported environment dump from `--startup`, and discrepancy warnings emitted during `ShutDown()`.
