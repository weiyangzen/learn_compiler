# Research: sources/gcc/gcc/testsuite/gcc.target/s390/spaceship-fp-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `spaceship-fp-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down floating-point three-way comparison lowering for the C++ spaceship operator patterns. Most of the interesting surface is macro-generated via `TEST`. Scenario-shaping options include `-O2 -mzarch -march=z13 -ffinite-math-only -fdump-tree-optimized`.

## Important APIs/data structures
Macro-generated API or testcase scaffolding comes from `TEST(T, U)`, `TEST(float, float)`, `TEST(double, double)`, `TEST(long double, longdouble)`. Supporting local macros include `TEST`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Macro expansion through `TEST` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 3 `if` condition(s), 4 `return` site(s). After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tc[edx]br\t`, `\tbrc`, `\tk[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, -128\)`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O2 -mzarch -march=z13 -ffinite-math-only -fdump-tree-optimized`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tc[edx]br\t`, `\tbrc`, `\tk[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, -128\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O2 -mzarch -march=z13 -ffinite-math-only -fdump-tree-optimized`. Final checks: `scan-tree-dump-times \.SPACESHIP \([^,]+, [^,]+, -128\) 3 optimized`, `scan-assembler-times \tc[edx]br\t 3`, `scan-assembler-not \tbrc`, `scan-assembler-not \tk[edx]br\t`. Assembler or dump expectations mention `\tc[edx]br\t`, `\tbrc`, `\tk[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, -128\)`.
