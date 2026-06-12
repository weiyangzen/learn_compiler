# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-73.c

## Purpose
This PR `tree-optimization/116501` file verifies that subtracting a 513-bit value from a 4-bit `_BitInt` and probing representability in `_BitInt(511)` correctly reports overflow.

## Important APIs/Data Structures
Global `_BitInt(4) a` defaults to zero. `foo(_BitInt(513) b)` returns `__builtin_sub_overflow_p(a, b, (_BitInt(511)) 0)`.

## Control Flow
`main` is only enabled for the `bitint575` effective target. It calls `foo` with one large repeating-pattern literal and aborts unless the predicate is true.

## Dependencies
The file depends on overflow builtin semantics across three different widths and on the DejaGnu `bitint575` effective target, which implies sufficiently wide `_BitInt` support.

## Integration Points
This is another middle-end overflow regression, but with the additional stress of a very small left operand widened into a much larger subtraction before narrowing to the probe type.

## Risks
Wrong common-type selection or incorrect destination-width reasoning can suppress the overflow flag and let the test fail silently elsewhere.

## Test/Build Signals
Success signal: `foo` returns nonzero. Build signal: the effective-target requirement provides the necessary width support.
