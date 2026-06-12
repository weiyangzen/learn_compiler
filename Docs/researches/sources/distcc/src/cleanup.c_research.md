# Research: sources/distcc/src/cleanup.c

## Purpose
`cleanup.c` maintains a process-local registry of temporary files and directories that should be removed on exit or signal-triggered shutdown.

## Important APIs/Data Structures
- Global volatile registry: `cleanups`, `cleanups_size`, and `n_cleanups`.
- `dcc_add_cleanup(const char *filename)`: records a path for later deletion.
- `dcc_cleanup_tempfiles()`: normal cleanup entry point.
- `dcc_cleanup_tempfiles_from_signal_handler()`: async-signal-conscious cleanup entry point.
- Internal `dcc_cleanup_tempfiles_inner(int from_signal_handler)`: shared deletion loop.

## Control Flow
`dcc_add_cleanup()` grows the registry without using `realloc`, preserving a valid pointer for signal-handler use at all times. Cleanup walks the registry backward so nested files are removed before directories. In signal-handler mode it avoids unsafe logging and freeing, while normal mode logs failed deletions and frees stored path strings.

## Dependencies
The file depends on `dcc_getenv_bool("DISTCC_SAVE_TEMPS", ...)`, tracing, exit codes, and standard `unlink`/`rmdir` filesystem calls.

## Integration Points
Client and daemon signal handlers call the signal-safe variant. Normal shutdown paths such as `atexit()` handlers use the ordinary cleanup entry point. Any code that creates temp paths can register them through `dcc_add_cleanup()`.

## Risks
Signal safety drives unusual implementation choices and some intentional memory leaks during fatal-signal cleanup. `DISTCC_SAVE_TEMPS=1` suppresses deletion but still drains the registry, which changes debugging and disk-usage behavior. The global mutable registry is process-local, so forked children inherit snapshots that may not reflect later parent changes.

## Test/Build Signals
Good signals are successful repeated cleanup calls, correct reverse-order deletion of nested temp trees, preservation of temp files under `DISTCC_SAVE_TEMPS`, and safe behavior when cleanup is triggered from signal handlers.
