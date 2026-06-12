# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compat/struct-align.c

## Purpose
This file is an abi compatibility torture test used by the `compat` harness. It verifies that two separately compiled views of the same aggregate layout or return convention agree at the C ABI boundary.

## Important APIs/data structures
- Function definitions present: h, g, f, main.
- Declared but externally satisfied interfaces: h, g, f, exit.
- Important data structures or typedef names: s.

## Control flow
The translation unit is split by the `COMPILER` macro into producer and consumer halves, which is how the compat harness checks cross-object ABI agreement. Visible control constructs include 8 if, 1 return. Pass/fail at runtime is usually expressed as a small sequence of checks followed by `abort` on mismatch.

## Dependencies
Runtime/library helpers touched explicitly: abort, exit. The compat tests also depend on the harness supplying different `COMPILER` values to compile producer and consumer objects separately.

## Integration points
- The file integrates with the standard GCC testsuite harness through its path placement and any implicit compile/run action derived from the surrounding suite.

## Risks
These compat cases rely on two object files agreeing on layout and calling convention, so silent ABI drift is the central failure mode.

## Test/build signals
Build/test signals: 52 source lines, runtime abort-based validation.
