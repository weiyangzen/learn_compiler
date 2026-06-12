# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-protector-guard-tls-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-protector-guard-tls-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Computing the address of the thread pointer on s390 involves multiple instructions and therefore bears the risk that the address of the canary or intermediate values of it are spilled and reloaded. Therefore, as a precaution compute the address always twice, i.e., one time for the prologue and one time for the epilogue. Its main purpose is to lock down stack-protector guard access, including global-versus-TLS guard placement. The concrete callable surface in this file is `test_0`, `test_1`. Scenario-shaping options include `-O2 -fstack-protector-all`.

## Important APIs/data structures
Defined entry points include `test_0`, `test_1`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `test_0`, `test_1`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tear\t%r[0-9]+,%a[01]`, `\tsllg\t%r[0-9]+,%r[0-9]+,32`, `\tmvc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tmvc\t100\(4,%r15\),20\(%r[0-9]+\)`, `\tclc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tclc\t100\(4,%r15\),20\(%r[0-9]+\)`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -fstack-protector-all`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tear\t%r[0-9]+,%a[01]`, `\tsllg\t%r[0-9]+,%r[0-9]+,32`, `\tmvc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tmvc\t100\(4,%r15\),20\(%r[0-9]+\)`, `\tclc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tclc\t100\(4,%r15\),20\(%r[0-9]+\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -fstack-protector-all`. Final checks: `scan-assembler-times \tear\t%r[0-9]+,%a[01] 8 target lp64`, `scan-assembler-times \tsllg\t%r[0-9]+,%r[0-9]+,32 4 target lp64`, `scan-assembler-times \tear\t%r[0-9]+,%a[01] 3 target ! lp64`, `scan-assembler-times \tmvc\t160\(8,%r15\),40\(%r[0-9]+\) 2 target lp64`, `scan-assembler-times \tmvc\t100\(4,%r15\),20\(%r[0-9]+\) 2 target ! lp64`, `scan-assembler-times \tclc\t160\(8,%r15\),40\(%r[0-9]+\) 2 target lp64`, `scan-assembler-times \tclc\t100\(4,%r15\),20\(%r[0-9]+\) 2 target ! lp64`. Assembler or dump expectations mention `\tear\t%r[0-9]+,%a[01]`, `\tsllg\t%r[0-9]+,%r[0-9]+,32`, `\tmvc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tmvc\t100\(4,%r15\),20\(%r[0-9]+\)`, `\tclc\t160\(8,%r15\),40\(%r[0-9]+\)`, `\tclc\t100\(4,%r15\),20\(%r[0-9]+\)`.
