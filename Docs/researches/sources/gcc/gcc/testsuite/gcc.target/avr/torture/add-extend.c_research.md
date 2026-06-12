# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/add-extend.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on addu_32_8, addu_32_16, addu_32_24, addu_24_8. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
`addu_32_8(u32 a, u8 b)`: returns/operates as `NI u32` and is part of the test surface.
`addu_32_16(u32 a, u16 b)`: returns/operates as `NI u32` and is part of the test surface.
`addu_32_24(u32 a, u24 b)`: returns/operates as `NI u32` and is part of the test surface.
`addu_24_8(u24 a, u8 b)`: returns/operates as `NI u24` and is part of the test surface.
`addu_24_16(u24 a, u16 b)`: returns/operates as `NI u24` and is part of the test surface.
`addu_16_8(u16 a, u8 b)`: returns/operates as `NI u16` and is part of the test surface.
`adds_32_8(s32 a, s8 b)`: returns/operates as `NI s32` and is part of the test surface.
`adds_32_16(s32 a, s16 b)`: returns/operates as `NI s32` and is part of the test surface.
Macros of note: `NI`, `MK_TEST`.
Typedefs present: `typedef __UINT8_TYPE__ u8`; `typedef __UINT16_TYPE__ u16`; `typedef __UINT32_TYPE__ u32`; `typedef __INT8_TYPE__ s8`; `typedef __INT16_TYPE__ s16`; `typedef __INT32_TYPE__ s32`.

## Control Flow
Execution flows through `main`, which drives helper routines such as `addu_32_8`, `addu_32_16`, `addu_32_24`, `addu_24_8`, `addu_24_16`, `addu_16_8`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run`.
