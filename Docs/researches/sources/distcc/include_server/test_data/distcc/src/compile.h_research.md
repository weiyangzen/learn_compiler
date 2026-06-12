# Research: sources/distcc/include_server/test_data/distcc/src/compile.h

## Purpose
Declares the main entry points for remote compilation dispatch and timed build orchestration.

## Important APIs/Data Structures
- `dcc_compile_remote(...)`: submits a compile job using source, preprocessed input, output filenames, host choice, and status return.
- `dcc_build_somewhere_timed(...)`: higher-level build launcher that chooses local or remote execution and measures the attempt.

## Control Flow
The header itself is declarative. Production flow implied here is: prepare arguments and filenames, dispatch through `dcc_compile_remote`, and wrap end-to-end build attempts through `dcc_build_somewhere_timed`.

## Dependencies
Uses `pid_t` and `struct dcc_hostdef`, tying it to process management and host selection subsystems.

## Integration Points
Included by the distcc client entry point in `distcc.c`, where the client eventually hands compiler arguments to `dcc_build_somewhere_timed`.

## Risks
The argument surface is wide and order-sensitive, which makes the API easy to misuse and hard to evolve without synchronized caller changes.

## Test/Build Signals
As a fixture header, it stresses prototype parsing and cross-header references rather than standalone compilation behavior.
