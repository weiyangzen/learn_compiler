# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-protector-guard-global-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-protector-guard-global-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down stack-protector guard access, including global-versus-TLS guard placement. The concrete callable surface in this file is `test_0`, `test_1`. Scenario-shaping options include `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record`.

## Important APIs/data structures
Defined entry points include `test_0`, `test_1`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `test_0`, `test_1`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\n1:\n\tlarl\t%r[0-9]+,__stack_chk_guard\n`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\n1:\n\tlarl\t%r[0-9]+,__stack_chk_guard\n`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record`. Final checks: `scan-assembler-times \n1:\n\tlarl\t%r[0-9]+,__stack_chk_guard\n 4`. Assembler or dump expectations mention `\n1:\n\tlarl\t%r[0-9]+,__stack_chk_guard\n`.
