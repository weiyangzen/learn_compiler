# Research: sources/gcc/gcc/testsuite/gcc.target/s390/isfinite-isinf-isnormal-signbit-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `isfinite-isinf-isnormal-signbit-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down math-classification helpers such as `isfinite`, `isinf`, `isnormal`, and `signbit` on S/390 floating-point instructions. Most of the interesting surface is macro-generated via `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL`. Scenario-shaping options include `-O2 -march=z9-ec -mzarch`.

## Important APIs/data structures
The builtin surface is `__builtin_signbit`, `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal`. Macro-generated API or testcase scaffolding comes from `SIGNBIT(T)`, `SIGNBIT(float)`, `SIGNBIT(double)`, `SIGNBIT(_Decimal32)`, `SIGNBIT(_Decimal64)`, `ISFINITE(T)`, `ISFINITE(float)`, `ISFINITE(double)`, `ISFINITE(_Decimal32)`, `ISFINITE(_Decimal64)`, `ISINF(T)`, `ISINF(float)`, and 8 more. Supporting local macros include `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Macro expansion through `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 4 `return` site(s). After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `tceb\t%f[0-9]+,1365`, `tcdb\t%f[0-9]+,1365`, `tdcet\t%f[0-9]+,1365`, `tdcdt\t%f[0-9]+,1365`, `tceb\t%f[0-9]+,4032`, `tcdb\t%f[0-9]+,4032`, `tdcet\t%f[0-9]+,4032`, `tdcdt\t%f[0-9]+,4032`, and 8 more.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -march=z9-ec -mzarch`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `tceb\t%f[0-9]+,1365`, `tcdb\t%f[0-9]+,1365`, `tdcet\t%f[0-9]+,1365`, `tdcdt\t%f[0-9]+,1365`, `tceb\t%f[0-9]+,4032`, `tcdb\t%f[0-9]+,4032`, `tdcet\t%f[0-9]+,4032`, `tdcdt\t%f[0-9]+,4032`, and 8 more, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_signbit`, `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -march=z9-ec -mzarch`. Final checks: `scan-assembler-times tceb\t%f[0-9]+,1365 1`, `scan-assembler-times tcdb\t%f[0-9]+,1365 1`, `scan-assembler-times tdcet\t%f[0-9]+,1365 1`, `scan-assembler-times tdcdt\t%f[0-9]+,1365 1`, `scan-assembler-times tceb\t%f[0-9]+,4032 1`, `scan-assembler-times tcdb\t%f[0-9]+,4032 1`, `scan-assembler-times tdcet\t%f[0-9]+,4032 1`, `scan-assembler-times tdcdt\t%f[0-9]+,4032 1`, and 8 more. Assembler or dump expectations mention `tceb\t%f[0-9]+,1365`, `tcdb\t%f[0-9]+,1365`, `tdcet\t%f[0-9]+,1365`, `tdcdt\t%f[0-9]+,1365`, `tceb\t%f[0-9]+,4032`, `tcdb\t%f[0-9]+,4032`, `tdcet\t%f[0-9]+,4032`, `tdcdt\t%f[0-9]+,4032`, `tceb\t%f[0-9]+,48`, `tcdb\t%f[0-9]+,48`, and 6 more.
