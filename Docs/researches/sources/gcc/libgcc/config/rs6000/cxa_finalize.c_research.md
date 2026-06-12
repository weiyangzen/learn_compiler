# Research: sources/gcc/libgcc/config/rs6000/cxa_finalize.c

## Purpose
Runs registered `__cxa_atexit` handlers for a specific DSO or for the whole process, with protection against duplicate execution and dynamic re-registration.

## Important APIs/data structures
- Exports `__cxa_finalize`.
- Uses `struct exit_function_list` from `exit.h`.
- Defines `catomic_compare_and_exchange_bool_acq` over `__atomic_compare_exchange`.

## Control flow
- Walks each exit-function block from newest slot to oldest.
- For matching `ef_cxa` entries, atomically flips the flavor to `ef_free`, demangles the callback if needed, invokes it, and restarts the outer scan if new handlers were registered during callback execution.
- Optionally calls `UNREGISTER_ATFORK` for module-local finalization.

## Dependencies
- Includes `<assert.h>`, `<stdlib.h>`, and `exit.h`.
- Consumes the registry maintained by `cxa_atexit.c`.

## Integration points
- Used by normal process termination and by DSO unload paths, including the AIX destructor shim in `crtcxa.c`.

## Risks
- Restart-on-mutation logic is necessary for correctness but easy to regress.
- Atomic state transitions must prevent double invocation under concurrent or reentrant teardown paths.

## Test/build signals
- Tests should cover module-specific finalization, global finalization, handler self-registration, and duplicate-call prevention.

