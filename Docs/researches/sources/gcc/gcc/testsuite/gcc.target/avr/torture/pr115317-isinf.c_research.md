# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/pr115317-isinf.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on tst_isinf, make_f, main. The pass/fail contract is a runtime result, typically through abort/exit behavior. The filename indicates it preserves behavior for the regression tracked by `pr115317-isinf.c`.

## Important APIs/Data Structures
`tst_isinf(float x, int val)`: returns/operates as `int` and is part of the test surface.
`make_f(__UINT32_TYPE__ i)`: returns/operates as `static float` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.

## Control Flow
Execution flows through `main`, which drives helper routines such as `tst_isinf`, `make_f`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`, `__builtin_huge_valf`, `__builtin_memcpy`, `__builtin_nanf`.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run { target { ! avr_tiny`.
