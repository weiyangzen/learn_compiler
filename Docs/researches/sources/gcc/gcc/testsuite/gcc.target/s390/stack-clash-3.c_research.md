# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-clash-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-clash-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down stack-clash probing sequences for large or unusual stack adjustments. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O2 -march=z900 -fstack-clash-protection -mbackchain`.

## Important APIs/data structures
Defined entry points include `foo`. The builtin surface is `__builtin_alloca`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `cg\t`, `c\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -march=z900 -fstack-clash-protection -mbackchain`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `cg\t`, `c\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_alloca` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -march=z900 -fstack-clash-protection -mbackchain`. Final checks: `scan-assembler-times "cg\t" 5 target s390_zarch`, `scan-assembler-times "c\t" 5 target ! s390_zarch`. Assembler or dump expectations mention `cg\t`, `c\t`.
