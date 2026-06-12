# Research: sources/gcc/gcc/testsuite/gcc.dg/strub-pr118007.c

## Purpose
This file is a GCC testsuite case for `strub-pr118007.c` focused on strub attribute and stack scrubbing behavior. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It targets GCC's stack scrubbing machinery, especially whether internal calls, volatile accesses, and historical regressions preserve the required cleanup contract. The visible callable surface centers on rb_ec_error_print. Compilation is shaped by options such as -fstrub=all -O2.

## Important APIs/data structures
- Functions declared or defined in the file: rb_ec_error_print.

## Control flow
Control enters through rb_ec_error_print when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler pipeline dependencies are selected with options such as -fstrub=all -O2. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fstrub=all -O2. `dg-warning` contributes declared inside parameter list. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/strub-pr118007.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 5 source lines, 234 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-warning` marker(s), strub attribute and stack scrubbing behavior.
