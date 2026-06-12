# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/builtins-2-flash.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on main. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
`main(void)`: returns/operates as `int` and is part of the test surface.
Global/static state used by the test: `const __flash char c0 = 1`; `const __flash1 char c1 = 1`.

## Control Flow
Execution is single-entry through `main`, with success/failure usually expressed by returning 0 or calling an abort/exit builtin.
Conditional branches are present and are part of the optimization/codegen scenario under test.

## Dependencies
Direct includes: `<stdlib.h>`.
Compiler builtins used: `__builtin_avr_flash_segment`.
Harness options constrain the compile: `"-std=gnu99 -Tavr51-flash1.x"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run { target { ! avr_tiny`. options=`"-std=gnu99 -Tavr51-flash1.x"`.
