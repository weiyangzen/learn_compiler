# Research: sources/gcc/gcc/testsuite/gcc.dg/strub-internal-pr113394.c

## Purpose
This file is a GCC testsuite case for `strub-internal-pr113394.c` focused on strub attribute and stack scrubbing behavior. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as gcc.c-torture/compile/20020210-1.c, PR c/5615. It targets GCC's stack scrubbing machinery, especially whether internal calls, volatile accesses, and historical regressions preserve the required cleanup contract. The visible callable surface centers on f. Compilation is shaped by options such as -fstrub=internal -g.

## Important APIs/data structures
- Functions declared or defined in the file: f.

## Control flow
Control enters through f when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler pipeline dependencies are selected with options such as -fstrub=internal -g. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fstrub=internal -g. `dg-warning` contributes anonymous struct. The source path `sources/gcc/gcc/testsuite/gcc.dg/strub-internal-pr113394.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 6 source lines, 204 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), strub attribute and stack scrubbing behavior.
