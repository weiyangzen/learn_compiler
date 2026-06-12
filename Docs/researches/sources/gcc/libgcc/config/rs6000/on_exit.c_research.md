# Research: sources/gcc/libgcc/config/rs6000/on_exit.c

## Purpose
Implements `on_exit` registration on rs6000 using the shared exit-function list infrastructure.

## Important APIs/data structures
- Exports `on_exit`.
- Uses `__new_exitfn`, `__exit_funcs`, and `struct exit_function` from `exit.h`.
- Uses an `eieio` memory barrier before publishing the slot flavor.

## Control flow
- Allocates a new exit-function slot, optionally mangles the callback pointer, stores the status-taking callback and argument, issues a write barrier, and marks the slot as `ef_on`.

## Dependencies
- Includes `<stdlib.h>` and `exit.h`.

## Integration points
- Shares the same registry as `atexit` and `__cxa_atexit`, enabling a unified exit-handler execution path.

## Risks
- Correctness depends on the shared slot-publication protocol and later consumers distinguishing `ef_on` from other slot types.

## Test/build signals
- Tests should confirm `on_exit` handlers receive the final process status and execute in expected order alongside other exit handlers.

