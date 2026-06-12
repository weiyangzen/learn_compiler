# Research: sources/gcc/gcc/testsuite/gcc.target/s390/load-and-test-fp-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `load-and-test-fp-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Use load-and-test instructions if compared for (in)equality and if variable `a` is dead after the comparison. For all other cases use compare-and-signal instructions. Its main purpose is to lock down the choice between load-and-test floating-point instructions and separate compare instructions. Scenario-shaping options include `-O3 -mzarch -march=z196`.

## Important APIs/data structures
Included headers contributing declarations or target intrinsics are `"load-and-test-fp.h"`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `ltdbr\t`, `cdbr\t`, `kdbr\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -mzarch -march=z196`. Source-level include dependencies are `"load-and-test-fp.h"`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `ltdbr\t`, `cdbr\t`, `kdbr\t`, which ties the test directly to S/390 lowering details. Local fixture headers or fragments such as `"load-and-test-fp.h"` tie it to sibling tests in the same directory.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -mzarch -march=z196`. Final checks: `scan-assembler-times "ltdbr\t" 2`, `scan-assembler-times "cdbr\t" 2`, `scan-assembler-times "kdbr\t" 8`. Assembler or dump expectations mention `ltdbr\t`, `cdbr\t`, `kdbr\t`.
