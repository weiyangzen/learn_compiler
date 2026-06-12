# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/fpdiv-lib.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `f`, `g`.

## Control Flow
Two tiny helpers each perform one division, one in `double` and one in `float`. The only control-flow of interest is the harness scan that decides whether GCC used reciprocal-estimate instructions or preserved a library-like divide path under the selected flags.

## Dependencies
Effective-target requirements: `ti_c67x`. Key compiler options: `-O2 -fno-reciprocal-math`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must not contain `rcpdp`. Assembly must not contain `rcpsp`. Primary build flags: `-O2 -fno-reciprocal-math`. Target gating: `ti_c67x`.
