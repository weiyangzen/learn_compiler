# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/pr84211-fuse-move-2.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on fn_crc_A, fn_crc_N, test1_crc, test_crc. The pass/fail contract is a runtime result, typically through abort/exit behavior. The filename indicates it preserves behavior for the regression tracked by `pr84211-fuse-move-2.c`.

## Important APIs/Data Structures
`fn_crc_A(unsigned x, unsigned y)`: returns/operates as `AI unsigned` and is part of the test surface.
`fn_crc_N(unsigned x, unsigned y)`: returns/operates as `NI unsigned` and is part of the test surface.
`test1_crc(unsigned x, unsigned y, int line)`: returns/operates as `AI void` and is part of the test surface.
`test_crc(void)`: returns/operates as `void` and is part of the test surface.
`fn_build4_A(char a, char b, char c, char d)`: returns/operates as `AI long` and is part of the test surface.
`fn_build4_N(char a, char b, char c, char d)`: returns/operates as `NI long` and is part of the test surface.
`test1_build4(char a, char b, char c, char d, int line)`: returns/operates as `AI void` and is part of the test surface.
`test_build4(void)`: returns/operates as `void` and is part of the test surface.
Macros of note: `NI`, `AI`.

## Control Flow
Execution flows through `main`, which drives helper routines such as `fn_crc_A`, `fn_crc_N`, `test1_crc`, `test_crc`, `fn_build4_A`, `fn_build4_N`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`.
Harness options constrain the compile: `-std=gnu99`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run`. options=`-std=gnu99`.
