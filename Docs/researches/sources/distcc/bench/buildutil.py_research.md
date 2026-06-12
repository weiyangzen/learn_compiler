# Research: sources/distcc/bench/buildutil.py

## Purpose
`buildutil.py` holds small utility functions shared across the benchmark subsystem for filesystem setup, shell command execution, file removal, and `DISTCC_HOSTS` manipulation.

## Important APIs/Data Structures
- `make_dir` creates directories recursively if absent.
- `run_cmd` executes a shell command with timing and optional expected-status enforcement.
- `rm_files` unlinks a set of files if they exist.
- `count_hosts` parses a distcc hosts specification and counts host entries.
- `tweak_hosts` truncates a hosts specification to `max_hosts` and appends per-host options.

## Control Flow
These are leaf helpers. The most consequential logic is in `count_hosts` and `tweak_hosts`, which skip host-list options beginning with `-`, reject `+zeroconf`, and either count or rewrite host entries while preserving option tokens.

## Dependencies
- Standard library only, imported locally inside functions.
- Shell command execution via `os.system`.

## Integration Points
- Used by `Project.py`, `Build.py`, `Summary.py`, and `compiler.py`.
- `tweak_hosts` directly shapes how benchmark runs constrain distcc fan-out.

## Risks
- `run_cmd` uses `os.system`, so shell quoting and exact exit-status semantics are weak.
- `+zeroconf` handling is explicit rejection, so benchmark automation cannot transparently support that host-discovery mode.

## Test/Build Signals
No dedicated tests exist. Signals are benchmark commands printing command lines and elapsed time, plus exceptions when status mismatches or invalid host specs are encountered.
