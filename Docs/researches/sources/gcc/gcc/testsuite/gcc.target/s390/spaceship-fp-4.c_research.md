# Research: sources/gcc/gcc/testsuite/gcc.target/s390/spaceship-fp-4.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `spaceship-fp-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as By time of writing this we emit kebr %f0,%f2 jo .L2 je .L3 jnh .L10 jg f3@PLT .L10: jg f2@PLT .L3: jg f1@PLT .L2: jg f4@PLT which is not optimal. Instead we could fold the conditional branch with the unconditional into something along the lines kebr %f0,%f2 jo f4@PLT je f1@PLT jnh f2@PLT jg f3@PLT. Its main purpose is to lock down floating-point three-way comparison lowering for the C++ spaceship operator patterns. Most of the interesting surface is macro-generated via `TEST`. Scenario-shaping options include `-O2 -mzarch -march=z13 -fdump-tree-optimized`.

## Important APIs/data structures
Callable declarations visible in the file include `f1`, `f2`, `f3`, `f4`. Macro-generated API or testcase scaffolding comes from `TEST(T, U)`, `TEST(float, float)`, `TEST(double, double)`, `TEST(long double, longdouble)`. Supporting local macros include `TEST`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Macro expansion through `TEST` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 3 `if` condition(s). After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tk[edx]br\t`, `\tloc`, `\tbrc`, `\tc[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, 0\)`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O2 -mzarch -march=z13 -fdump-tree-optimized`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tk[edx]br\t`, `\tloc`, `\tbrc`, `\tc[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, 0\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O2 -mzarch -march=z13 -fdump-tree-optimized`. Final checks: `scan-tree-dump-times \.SPACESHIP \([^,]+, [^,]+, 0\) 3 optimized`, `scan-assembler-times \tk[edx]br\t 3`, `scan-assembler-not \tloc`, `scan-assembler-not \tbrc`, `scan-assembler-not \tc[edx]br\t`. Assembler or dump expectations mention `\tk[edx]br\t`, `\tloc`, `\tbrc`, `\tc[edx]br\t`, `\.SPACESHIP \([^,]+, [^,]+, 0\)`.
