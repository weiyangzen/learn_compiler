# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/fuse-add.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on add1, add2, add3, add4. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
`add1(const uint64_t *aa, const uint64_t *bb)`: returns/operates as `uint64_t` and is part of the test surface.
`add2(const __flash uint64_t *aa, const uint64_t *bb)`: returns/operates as `uint64_t` and is part of the test surface.
`add3(const uint64_t *aa, const __flash uint64_t *bb)`: returns/operates as `uint64_t` and is part of the test surface.
`add4(const __flash uint64_t *aa, const __flash uint64_t *bb)`: returns/operates as `uint64_t` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.
Typedefs present: `typedef __UINT64_TYPE__ uint64_t`.

## Control Flow
Execution flows through `main`, which drives helper routines such as `add1`, `add2`, `add3`, `add4`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.
Harness options constrain the compile: `"-std=gnu99"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run`. options=`"-std=gnu99"`.
