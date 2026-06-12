# Research: sources/distcc/contrib/distcc.sh

## Purpose
This contributed shell wrapper lets users place a script named like a compiler (`cc`, `gcc`, etc.) earlier on `PATH` so ordinary build systems invoke `distcc` without editing makefiles.

## Important APIs/Data Structures
- `DISTCC_HOME` is defined but not materially used in the active logic.
- `name=\`basename $0\`` infers which compiler alias the script is impersonating.
- The script scans `PATH` to find the real compiler binary with the same name outside the current working directory.

## Control Flow
If invoked as `distcc`, the script prints usage guidance and exits, because it expects to be symlinked under a compiler name. Otherwise it iterates through `PATH`, searching for an executable named after `$0` in a different directory, and if found executes `distcc <real-compiler> $@`; if not found it prints `<name>: not found`.

## Dependencies
- POSIX shell, `basename`, and `pwd`.
- External `distcc` binary available on `PATH`.

## Integration Points
- Intended as a user-space masquerade layer for existing build tools.
- Similar in spirit to the benchmark subsystem’s generated shell-script farms, but hand-installed rather than generated per run.

## Risks
- Uses `exec "distcc $item/$name $@"`, which depends on shell parsing and is fragile with argument quoting.
- PATH scanning logic is simplistic and can misbehave with unusual directories or names.
- `DISTCC_HOME` suggests stale or incomplete historical design.

## Test/Build Signals
No direct tests exist. Runtime signal is that invoking the symlinked wrapper dispatches to `distcc` with the intended real compiler.
