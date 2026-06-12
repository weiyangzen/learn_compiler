# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/tiny-absdata-1.c

## Purpose
This file is a code-generation scan test under GCC's AVR target testsuite. The executable logic centers on get_1, get_2, get_3, put_1.

## Important APIs/Data Structures
`get_1(void)`: returns/operates as `char` and is part of the test surface.
`get_2(void)`: returns/operates as `int` and is part of the test surface.
`get_3(void)`: returns/operates as `char` and is part of the test surface.
`put_1(char b)`: returns/operates as `void` and is part of the test surface.
`put_2(int b)`: returns/operates as `void` and is part of the test surface.
`put_3(void)`: returns/operates as `void` and is part of the test surface.
`put_4(void)`: returns/operates as `void` and is part of the test surface.
Typedefs present: `typedef struct`.
Structured types present: `struct (anonymous)`.

## Control Flow
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
Integration with DejaGnu is strong: `dg-final` directives inspect the emitted assembly and turn backend code shape into the actual test oracle.

## Risks
Primary risks: assembly string matching is brittle if mnemonics, spacing, or peephole choices change without a semantic regression; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`compile`.
Post-build checks: `{ scan-assembler "lds r\[0-9\]+,varA"`; `{ scan-assembler "lds r\[0-9\]+,arrayA\\+6"`; `{ scan-assembler "lds r\[0-9\]+,arrayA\\+6\\+1"`; `{ scan-assembler "lds r\[0-9\]+,abc"`; `{ scan-assembler "lds r\[0-9\]+,abc\\+1"`; `{ scan-assembler "lds r\[0-9\]+,abc\\+2"`; `{ scan-assembler "sts varB,"`; `{ scan-assembler "sts arrayB\\+6,"`; `{ scan-assembler "sts arrayB\\+6\\+1,"`; `{ scan-assembler "sts arrayC,"`.
Effective-target requirements: `avr_tiny`.
