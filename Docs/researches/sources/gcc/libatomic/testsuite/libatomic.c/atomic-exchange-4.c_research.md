# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-exchange-4.c
## Purpose
- Validates 8-byte exchange semantics for direct and generic atomic APIs.

## Important APIs/Data Structures
- Uses `long long` globals and both exchange builtins.
- Includes `dg-options ""` to avoid target-specific extra flag assumptions.

## Control Flow
- Repeatedly exchanges incrementing values while verifying returned previous values and final stored values across the major memory orders.
- Repeats the exact assertions through the generic exchange interface.

## Dependencies
- Depends on working 8-byte exchange support on the target.

## Integration Points
- Covers the 8-byte exact exchange path and the generic wrapper that should dispatch to it when alignment permits.

## Risks
- Single-threaded semantics only; no contention or lock-free progress properties are tested.

## Test/Build Signals
- Passing confirms correct 8-byte exchange semantics and symbol availability.
