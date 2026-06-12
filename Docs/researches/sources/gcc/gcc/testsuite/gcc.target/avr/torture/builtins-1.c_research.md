# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/builtins-1.c

## Purpose
This file is a code-generation scan test under GCC's AVR target testsuite. The executable logic centers on nop, sei, cli, wdr. The pass/fail contract is mostly expressed as absence checks on generated assembly.

## Important APIs/Data Structures
`nop(void)`: returns/operates as `void` and is part of the test surface.
`sei(void)`: returns/operates as `void` and is part of the test surface.
`cli(void)`: returns/operates as `void` and is part of the test surface.
`wdr(void)`: returns/operates as `void` and is part of the test surface.
`sleep(void)`: returns/operates as `void` and is part of the test surface.
`fmul(char a, char b)`: returns/operates as `char` and is part of the test surface.
`fmuls(char a, char b)`: returns/operates as `char` and is part of the test surface.
`fmulsu(char a, char b)`: returns/operates as `char` and is part of the test surface.

## Control Flow
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_avr_cli`, `__builtin_avr_delay_cycles`, `__builtin_avr_fmul`, `__builtin_avr_fmuls`, `__builtin_avr_fmulsu`, `__builtin_avr_nop`, `__builtin_avr_sei`, `__builtin_avr_sleep`, `__builtin_avr_swap`, `__builtin_avr_wdr`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
Integration with DejaGnu is strong: `dg-final` directives inspect the emitted assembly and turn backend code shape into the actual test oracle.

## Risks
Primary risks: assembly string matching is brittle if mnemonics, spacing, or peephole choices change without a semantic regression; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`compile`.
Post-build checks: `{ scan-assembler-not "__builtin_avr_"`.
