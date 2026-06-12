# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-100.c

## Purpose
Regression test for optimized control flow around functions that return wide `_BitInt(325)` values and are marked `returns_twice`. It mixes those calls with conditionals, computed gotos, and updates in 575-bit temporaries.

## Important APIs/Data Structures
Functions `bar` and `garply` return `_BitInt(325)` and are marked `returns_twice, noipa`; callers `baz`, `qux`, `corge`, `freddy`, `quux`, `grault`, and `plugh` pass `_BitInt(575)` values through different control-flow shapes. External `foo(int)` supplies opaque side effects.

## Control Flow
The file covers direct tail returns, branches that call `foo`, computed-goto dispatch through label arrays, repeated calls separated by mutations of `_BitInt(575)` locals, and multi-argument wide calls.

## Dependencies
Requires `bitint575` and `-O2`.

## Integration Points
Exercises middle-end CFG handling, call expansion for wide return values, liveness around `returns_twice`, and backend lowering for wide arguments in nontrivial control flow.

## Risks
`returns_twice` is notoriously fragile under optimization. Mixing it with large integer modes and computed gotos raises the risk of corrupted temporaries or mis-modeled control edges.

## Test/Build Signals
Compile-only signal. The file exists to catch optimizer or RTL regressions rather than user-visible runtime output.
