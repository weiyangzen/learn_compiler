# Research: sources/gcc/libatomic/fence.c
## Purpose
- Provides out-of-line library definitions for the `<stdatomic.h>` fence functions so callers can link against concrete `atomic_thread_fence` and `atomic_signal_fence` symbols.

## Important APIs/Data Structures
- Includes `<stdatomic.h>` and defines `(atomic_thread_fence)(memory_order)` plus `(atomic_signal_fence)(memory_order)`.
- Uses `memory_order` from the C atomic API instead of any libatomic-private type.

## Control Flow
- Each wrapper forwards its `order` argument directly to the corresponding standard atomic macro or builtin.
- There is no branching or fallback logic in this file.

## Dependencies
- Depends on the compiler's `<stdatomic.h>` definitions and the runtime build environment that exports these names from libatomic.

## Integration Points
- Supplies linkable fence symbols for code that cannot inline the standard atomic operations or expects a runtime library implementation.
- Complements `host-config.h` barrier helpers, which are internal and not public ABI entry points.

## Risks
- Correctness depends on the standard header mapping the calls to real compiler builtins rather than recursively referring back to the same exported symbol.
- This file has no local validation of legal `memory_order` values.

## Test/Build Signals
- Build success shows that `<stdatomic.h>` is usable in the target configuration.
- No listed direct test targets call these wrappers, so regressions would mainly surface as link or conformance failures elsewhere.
