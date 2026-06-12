# Research: sources/gcc/libgcc/config/rs6000/cxa_atexit.c

## Purpose
Implements the rs6000 exit-handler registry used by `__cxa_atexit`, `atexit`, and related teardown paths.

## Important APIs/data structures
- Exports `__cxa_atexit`, `__internal_atexit`, `__new_exitfn`, `__exit_funcs`, and `__new_exitfn_called`.
- Uses `struct exit_function` and `struct exit_function_list` from `exit.h`.
- Defines a local `initial` block and an `eieio`-based `atomic_write_barrier`.

## Control flow
- `__internal_atexit` allocates a slot, optionally mangles the function pointer, stores callback metadata, publishes it with a write barrier, and marks the slot as `ef_cxa`.
- `__new_exitfn` scans the linked list for free capacity, reuses empty blocks, or allocates a new block with `calloc`, then marks the slot provisionally used.
- `__cxa_atexit` is a thin wrapper that registers into `__exit_funcs`.

## Dependencies
- Includes `<assert.h>`, `<stdlib.h>`, and `exit.h`.
- Cooperates with `__cxa_finalize`, `atexit.c`, and `on_exit.c`.

## Integration points
- Central registry for C++ destructor callbacks and generic process/module exit handlers on this target-specific libgcc path.

## Risks
- The lock-free publication scheme relies on ordering from `eieio` and atomic slot-state transitions used elsewhere.
- Late registrations during teardown are tracked by `__new_exitfn_called`, so incorrect updates can cause missed handlers or duplicate runs.

## Test/build signals
- Good tests register multiple handlers across several blocks, mix `atexit` and `__cxa_atexit`, and validate order and one-time execution.

