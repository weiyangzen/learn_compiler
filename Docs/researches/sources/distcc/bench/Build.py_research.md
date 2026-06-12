# Research: sources/distcc/bench/Build.py

## Purpose
`Build.py` models one benchmark build scenario: a specific `Project` built with a specific `CompilerSpec`, optionally repeated for timing analysis.

## Important APIs/Data Structures
- `TimeInfo` stores `real`, `system`, `user`, and `include_server` timing values.
- `Build` stores project/compiler references plus derived paths like `base_dir`, `unpacked_dir`, `build_dir`, `log_dir`, and `configure_done`.
- `RE_TIME` parses `time -p` output from build logs.
- Key methods are `unpack`, `configure`, `build`, `clean`, `scrub`, `did_configure`, and `build_actions`.

## Control Flow
Construction derives the build directory layout from the current working directory, project name, and compiler name. `configure` writes logs, injects `CC`, `CXX`, and `DISTCC_LOG`, and marks success with `bench-configure.done`. `build` optionally runs `pre_build_cmd`, rewrites `DISTCC_HOSTS` via `buildutil.tweak_hosts`, wraps the build command with `time -p`, and parses timing plus include-server timing from logs. `build_actions` orchestrates the configured action list, repeats builds as requested, and stores either timing records or failure markers in the shared `Summary`.

## Dependencies
- Peer modules: `Project`, `compiler`, and `buildutil`.
- Standard modules `re`, `os`, `sys`, `time`.
- External commands `tar`, `make`, and the project’s configure/build commands.

## Integration Points
- Called by `benchmark.py` for each project/compiler combination.
- Uses `prepare_shell_script_farm` to force compiler invocations through generated distcc wrappers.
- Produces log files consumed by humans and parsed internally for benchmark statistics.

## Risks
- Uses `os.system` and shell command strings throughout, so quoting and environment inheritance are fragile.
- The include-server timing parser depends on a specific log line format and hard-coded token index.
- Failure handling stores coarse string markers, which simplifies reporting but loses structured diagnostics.

## Test/Build Signals
Operational signals are build return codes, presence of `bench-configure.done`, parsed `time -p` output, and summary rows. There are no direct unit tests in the file, so regressions surface through benchmark execution or downstream timing parse failures.
