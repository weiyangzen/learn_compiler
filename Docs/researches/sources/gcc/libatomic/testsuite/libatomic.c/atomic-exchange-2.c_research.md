# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-exchange-2.c
## Purpose
- Verifies 2-byte exchange operations through both direct and generic atomic interfaces.

## Important APIs/Data Structures
- Uses `short` globals `v`, `count`, and `ret`.
- Calls `__atomic_exchange_n` and `__atomic_exchange`.

## Control Flow
- Steps through all supported memory orders, ensuring each exchange returns the previous value and stores the incremented replacement.
- Repeats the same assertions with the generic exchange function.

## Dependencies
- Depends on 2-byte exchange support and the testsuite runtime harness.

## Integration Points
- Covers the width-specific exchange backend and the generic dispatcher for a subword-but-common scalar size.

## Risks
- Does not directly validate adjacent-byte preservation on implementations using larger-word CAS.

## Test/Build Signals
- Successful execution confirms 2-byte exchange correctness for both APIs.
