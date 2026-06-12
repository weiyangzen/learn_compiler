# Research: sources/gcc/gcc/testsuite/gcc.target/avr/pr122222-sitod.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on testu, tests, main, main. The pass/fail contract is a runtime result, typically through abort/exit behavior. The filename indicates it preserves behavior for the regression tracked by `pr122222-sitod.c`.

## Important APIs/Data Structures
`testu(void)`: returns/operates as `void` and is part of the test surface.
`tests(void)`: returns/operates as `void` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.
Macros of note: `ARRAY_SIZE`.
Typedefs present: `typedef long double D`; `typedef __INT32_TYPE__  int32_t`; `typedef __UINT32_TYPE__ uint32_t`; `typedef __UINT8_TYPE__  uint8_t`.

## Control Flow
Execution flows through `main`, which drives helper routines such as `testu`, `tests`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.
Harness options constrain the compile: `{ -std=gnu99 -Os -mcall-prologues`.

## Integration Points
The main integration point is the generic AVR GCC testsuite harness that compiles or runs this translation unit under target-specific settings.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers.

## Test/Build Signals
Harness configuration: mode=`run { target { ! avr_tiny`. options=`{ -std=gnu99 -Os -mcall-prologues`.
