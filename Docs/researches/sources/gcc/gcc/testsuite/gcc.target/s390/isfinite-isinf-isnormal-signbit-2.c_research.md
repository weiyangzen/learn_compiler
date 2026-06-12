# Research: sources/gcc/gcc/testsuite/gcc.target/s390/isfinite-isinf-isnormal-signbit-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `isfinite-isinf-isnormal-signbit-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down math-classification helpers such as `isfinite`, `isinf`, `isnormal`, and `signbit` on S/390 floating-point instructions. Scenario-shaping options include `-O2 -march=z13 -mzarch`.

## Important APIs/data structures
Included headers contributing declarations or target intrinsics are `"isfinite-isinf-isnormal-signbit.h"`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `tcxb\t%f[0-9]+,1365`, `tdcxt\t%f[0-9]+,1365`, `tcxb\t%f[0-9]+,4032`, `tdcxt\t%f[0-9]+,4032`, `tcxb\t%f[0-9]+,48`, `tdcxt\t%f[0-9]+,48`, `tcxb\t%f[0-9]+,768`, `tdcxt\t%f[0-9]+,192`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -march=z13 -mzarch`. Source-level include dependencies are `"isfinite-isinf-isnormal-signbit.h"`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `tcxb\t%f[0-9]+,1365`, `tdcxt\t%f[0-9]+,1365`, `tcxb\t%f[0-9]+,4032`, `tdcxt\t%f[0-9]+,4032`, `tcxb\t%f[0-9]+,48`, `tdcxt\t%f[0-9]+,48`, `tcxb\t%f[0-9]+,768`, `tdcxt\t%f[0-9]+,192`, which ties the test directly to S/390 lowering details. Local fixture headers or fragments such as `"isfinite-isinf-isnormal-signbit.h"` tie it to sibling tests in the same directory.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -march=z13 -mzarch`. Final checks: `scan-assembler-times tcxb\t%f[0-9]+,1365 0 target lp64 SIGNBIT long double`, `scan-assembler-times tdcxt\t%f[0-9]+,1365 0 target lp64 SIGNBIT _Decimal128`, `scan-assembler-times tcxb\t%f[0-9]+,1365 1 target ! lp64 SIGNBIT long double`, `scan-assembler-times tdcxt\t%f[0-9]+,1365 1 target ! lp64 SIGNBIT _Decimal128`, `scan-assembler-times tcxb\t%f[0-9]+,4032 1 ISFINITE long double`, `scan-assembler-times tdcxt\t%f[0-9]+,4032 1 ISFINITE _Decimal128`, `scan-assembler-times tcxb\t%f[0-9]+,48 1 ISINF long double`, `scan-assembler-times tdcxt\t%f[0-9]+,48 1 ISINF _Decimal128`, and 2 more. Assembler or dump expectations mention `tcxb\t%f[0-9]+,1365`, `tdcxt\t%f[0-9]+,1365`, `tcxb\t%f[0-9]+,4032`, `tdcxt\t%f[0-9]+,4032`, `tcxb\t%f[0-9]+,48`, `tdcxt\t%f[0-9]+,48`, `tcxb\t%f[0-9]+,768`, `tdcxt\t%f[0-9]+,192`.
