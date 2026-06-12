# Research: sources/gcc/gcc/testsuite/gcc.target/s390/risbg-ll-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `risbg-ll-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test use of RISBG vs RISBGN on zEC12. Its main purpose is to lock down RISBG-based rotate, shift, and mask canonicalization on S/390. The concrete callable surface in this file is `f1`, `f2`, `f2_cconly`. Scenario-shaping options include `-O3 -march=zEC12 -mzarch -fno-asynchronous-unwind-tables`.

## Important APIs/data structures
Defined entry points include `f1`, `f2`, `f2_cconly`. Supporting local macros include `i64`, `ui64`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 2 `if` condition(s), 3 `return` site(s). Named functions participating directly are `f1`, `f2`, `f2_cconly`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `f1:\n\trisbgn\t%r2,%r3,60,62,0`, `f1:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbgn\t%r3,%r5,60,62,0\n`, `f2:\n\trisbg\t%r2,%r3,60,62,0\n\tbner\t%r14\n\tjg\tf2_foo.*\n`, `f2:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0`, `f2_cconly:\n\trisbg\t%r2,%r3,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`, `f2_cconly:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`.

## Dependencies
DejaGNU drives it with mode `compile target s390x-*-*`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch -fno-asynchronous-unwind-tables`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `f1:\n\trisbgn\t%r2,%r3,60,62,0`, `f1:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbgn\t%r3,%r5,60,62,0\n`, `f2:\n\trisbg\t%r2,%r3,60,62,0\n\tbner\t%r14\n\tjg\tf2_foo.*\n`, `f2:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0`, `f2_cconly:\n\trisbg\t%r2,%r3,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`, `f2_cconly:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target s390x-*-*`. Compiler options: `-O3 -march=zEC12 -mzarch -fno-asynchronous-unwind-tables`. Final checks: `scan-assembler "f1:\n\trisbgn\t%r2,%r3,60,62,0" target lp64`, `scan-assembler "f1:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbgn\t%r3,%r5,60,62,0\n" target ! lp64`, `scan-assembler "f2:\n\trisbg\t%r2,%r3,60,62,0\n\tbner\t%r14\n\tjg\tf2_foo.*\n" target lp64`, `scan-assembler "f2:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0" target ! lp64`, `scan-assembler "f2_cconly:\n\trisbg\t%r2,%r3,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n" target lp64`, `scan-assembler "f2_cconly:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n" target ! lp64`. Assembler or dump expectations mention `f1:\n\trisbgn\t%r2,%r3,60,62,0`, `f1:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbgn\t%r3,%r5,60,62,0\n`, `f2:\n\trisbg\t%r2,%r3,60,62,0\n\tbner\t%r14\n\tjg\tf2_foo.*\n`, `f2:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0`, `f2_cconly:\n\trisbg\t%r2,%r3,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`, `f2_cconly:\n\trisbgn\t%r3,%r2,0,0\\\+32-1,64-0-32\n\trisbg\t%r3,%r5,60,62,0\n\tber\t%r14\n\tjg\tf2_bar(@PLT)?\n`.
