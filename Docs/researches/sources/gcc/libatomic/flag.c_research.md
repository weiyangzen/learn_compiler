# Research: sources/gcc/libatomic/flag.c
## Purpose
- Exposes out-of-line runtime definitions for the `atomic_flag` operations from `<stdatomic.h>`.

## Important APIs/Data Structures
- Wraps `atomic_flag_test_and_set`, `atomic_flag_test_and_set_explicit`, `atomic_flag_clear`, and `atomic_flag_clear_explicit`.
- Uses `volatile atomic_flag *` and `memory_order` from the C standard atomic interface.

## Control Flow
- Each exported function simply forwards its arguments to the standard atomic operation and returns the builtin result when applicable.
- No local branching or fallback logic is present.

## Dependencies
- Depends on `<stdatomic.h>` and the compiler's implementation of atomic flag builtins.

## Integration Points
- Provides public ABI symbols for callers that require runtime-linked atomic flag operations instead of header-only expansion.
- Sits alongside `fence.c` as a thin standard-API wrapper layer rather than the internal lock/CAS machinery used by sized atomics.

## Risks
- As with the fence wrappers, correctness assumes the standard macro expands to a builtin instead of accidentally re-entering the exported symbol.
- This file does not validate memory-order misuse beyond whatever diagnostics the compiler provides.

## Test/Build Signals
- Build success confirms `<stdatomic.h>` support for `atomic_flag`.
- No listed direct tests target these wrappers, so failures would likely appear as link problems or downstream ABI regressions.
