# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/builtins-2.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. The executable logic centers on f1, main. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
`f1(void)`: returns/operates as `void` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.

## Control Flow
Execution flows through `main`, which drives helper routines such as `f1`.

## Dependencies
Direct includes: `<stdlib.h>`.
Compiler builtins used: `__builtin_avr_cli`, `__builtin_avr_delay_cycles`, `__builtin_avr_fmul`, `__builtin_avr_fmuls`, `__builtin_avr_fmulsu`, `__builtin_avr_insert_bits`, `__builtin_avr_nop`, `__builtin_avr_sei`, `__builtin_avr_sleep`, `__builtin_avr_swap`.
Harness options constrain the compile: `"-std=gnu99"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run`. options=`"-std=gnu99"`.
