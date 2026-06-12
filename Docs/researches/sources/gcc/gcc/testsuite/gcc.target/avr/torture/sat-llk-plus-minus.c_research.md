# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/sat-llk-plus-minus.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. It is wired around local helper content from "fix-types.h", "vals-llk.def", "vals-llk.def". The executable logic centers on ss_add2_99, ss_add_99, ss_sub2_99, ss_sub_99. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
`ss_add2_99(satfx_t a)`: returns/operates as `satfx_t` and is part of the test surface.
`ss_add_99(satfx_t a)`: returns/operates as `satfx_t` and is part of the test surface.
`ss_sub2_99(satfx_t a)`: returns/operates as `satfx_t` and is part of the test surface.
`ss_sub_99(satfx_t a)`: returns/operates as `satfx_t` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.
Macros of note: `VAL`, `VAL`.
Typedefs present: `typedef long long _Accum fx_t`; `typedef long long _Sat _Accum satfx_t`; `typedef long long intfx_t`.

## Control Flow
Execution flows through `main`, which drives helper routines such as `ss_add2_99`, `ss_add_99`, `ss_sub2_99`, `ss_sub_99`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.

## Dependencies
Direct includes: `"fix-types.h"`, `"vals-llk.def"`, `"vals-llk.def"`.
Compiler builtins used: `__builtin_memcpy`.
Harness options constrain the compile: `"-std=gnu99 -fwrapv"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
Local headers tie this file to shared test fixtures, so behavior is partly centralized outside the translation unit while options remain local.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run { target { ! avr_tiny`. options=`"-std=gnu99 -fwrapv"`.
