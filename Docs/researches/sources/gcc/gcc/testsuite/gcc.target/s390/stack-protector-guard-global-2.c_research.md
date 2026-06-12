# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-protector-guard-global-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-protector-guard-global-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down stack-protector guard access, including global-versus-TLS guard placement. Scenario-shaping options include `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record -fPIC`.

## Important APIs/data structures
Included headers contributing declarations or target intrinsics are `"stack-protector-guard-global-1.c"`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\n1:\n\t(larl|lg?rl)\t%r[0-9]+,__stack_chk_guard@GOTENT\n`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record -fPIC`. Source-level include dependencies are `"stack-protector-guard-global-1.c"`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\n1:\n\t(larl|lg?rl)\t%r[0-9]+,__stack_chk_guard@GOTENT\n`, which ties the test directly to S/390 lowering details. Local fixture headers or fragments such as `"stack-protector-guard-global-1.c"` tie it to sibling tests in the same directory.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -fstack-protector-all -mstack-protector-guard=global -mstack-protector-guard-record -fPIC`. Final checks: `scan-assembler-times \n1:\n\t(larl|lg?rl)\t%r[0-9]+,__stack_chk_guard@GOTENT\n 4`. Assembler or dump expectations mention `\n1:\n\t(larl|lg?rl)\t%r[0-9]+,__stack_chk_guard@GOTENT\n`.
