# Research: sources/gcc/gcc/testsuite/gcc.target/avr/pr115830-sub-ext.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on main. The pass/fail contract is a runtime result, typically through abort/exit behavior. The filename indicates it preserves behavior for the regression tracked by `pr115830-sub-ext.c`.

## Important APIs/Data Structures
`main(void)`: returns/operates as `int` and is part of the test surface.
Macros of note: `AI`, `NI`, `MK_FUN`.
Typedefs present: `typedef __UINT8_TYPE__ u8`; `typedef __INT8_TYPE__  i8`; `typedef __UINT16_TYPE__ u16`; `typedef __INT16_TYPE__  i16`; `typedef __UINT32_TYPE__ u32`; `typedef __INT32_TYPE__  i32`.

## Control Flow
Execution is single-entry through `main`, with success/failure usually expressed by returning 0 or calling an abort/exit builtin.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_abort`.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.
Harness options constrain the compile: `{ -std=c99 -Os`.

## Integration Points
The main integration point is the generic AVR GCC testsuite harness that compiles or runs this translation unit under target-specific settings.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers.

## Test/Build Signals
Harness configuration: mode=`run`. options=`{ -std=c99 -Os`.
