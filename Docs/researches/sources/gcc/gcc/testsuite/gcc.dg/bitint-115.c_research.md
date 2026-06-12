# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-115.c

## Purpose
Checks that legacy `__sync_fetch_and_add` rejects `_BitInt(128)` pointers on targets lacking native `int128` support.

## Important APIs/Data Structures
Function `foo(_BitInt(128) *b)` invokes `__sync_fetch_and_add(b, 1)` with a target-conditional expected incompatibility error.

## Control Flow
Single builtin call.

## Dependencies
Requires `bitint575`, `-std=c23`, and uses target condition `{ ! int128 }` for the expected error.

## Integration Points
Exercises builtin overload resolution and backend capability gating for old-style atomic sync builtins.

## Risks
If GCC accepts unsupported operands here, code generation may fail later or silently use an invalid implementation path.

## Test/Build Signals
Compile-only signal with a conditional error expectation on non-`int128` targets.
