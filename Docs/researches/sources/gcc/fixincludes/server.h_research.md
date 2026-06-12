# Research: sources/gcc/fixincludes/server.h

## Purpose
`server.h` declares the process-communication API used by the non-`SEPARATE_FIX_PROC` shell server path. It is a small interface layer between `server.c`, `procopen.c`, and `fixincl.c`.

## Important APIs/Data Structures
- `t_fd_pair`: raw read/write file descriptor pair.
- `t_pf_pair`: buffered `FILE *` read/write pair.
- Process helpers:
  `run_shell`
  `proc2_fopen`
  `proc2_open`
  `chain_open`
  `close_server`

## Control Flow
The header contributes no runtime flow. Its role is to standardize how callers request:
- a reusable shell command server via `run_shell`
- a fully buffered child pipe pair via `proc2_fopen`
- raw-pipe process chaining via `chain_open` and `proc2_open`

## Dependencies
- Requires `FILE`, `pid_t`, and `tCC` to already be visible through the including compilation unit, which in practice comes from `fixlib.h`.
- Is conditionally included by `fixincl.c` when `SEPARATE_FIX_PROC` is not defined.

## Integration Points
- `server.c` provides the persistent shell implementation behind `run_shell`.
- `procopen.c` provides the child-process helpers declared here.
- `fixincl.c` uses `run_shell` for shell tests in non-separate-process builds.

## Risks
- The header is intentionally thin, so type drift between declarations and implementations would be easy to miss without full recompilation.
- Because it mixes raw fd and `FILE *` APIs, callers must respect ownership boundaries carefully.

## Test/Build Signals
- Build signal is successful cross-module linkage between declarations here and definitions in `server.c`/`procopen.c`.
- Runtime signal is indirect: if the server API is inconsistent, shell-based fixes and tests fail immediately.
