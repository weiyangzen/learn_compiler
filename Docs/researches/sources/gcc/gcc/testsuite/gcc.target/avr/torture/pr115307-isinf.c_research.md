# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/pr115307-isinf.c

## Purpose
This file is a code-generation scan test under GCC's AVR target testsuite. The executable logic centers on call_isinff, call_isinf, call_isinfl. The pass/fail contract is mostly expressed as absence checks on generated assembly. The filename indicates it preserves behavior for the regression tracked by `pr115307-isinf.c`.

## Important APIs/Data Structures
`call_isinff(float f)`: returns/operates as `int` and is part of the test surface.
`call_isinf(double f)`: returns/operates as `int` and is part of the test surface.
`call_isinfl(long double f)`: returns/operates as `int` and is part of the test surface.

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
Post-build checks: `{ scan-assembler-not "unord"`.
