# Research: sources/gcc/gcc/testsuite/gcc.target/s390/spaceship-int-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `spaceship-int-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down integer three-way comparison lowering for spaceship-style idioms. Most of the interesting surface is macro-generated via `TEST`. Scenario-shaping options include `-O2 -march=z17 -fdump-tree-optimized`.

## Important APIs/data structures
Macro-generated API or testcase scaffolding comes from `TEST(T, U)`, `TEST(__int128, sint128)`, `TEST(unsigned __int128, uint128)`. Supporting local macros include `TEST`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Macro expansion through `TEST` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 2 `if` condition(s), 3 `return` site(s). After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tvecq\t`, `\tveclq\t`, `\tloc`, `\.SPACESHIP \([^,]+, [^,]+, -1\)`, `\.SPACESHIP \([^,]+, [^,]+, 1\)`.

## Dependencies
DejaGNU drives it with mode `compile target int128`. Compiler-option dependencies include `-O2 -march=z17 -fdump-tree-optimized`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tvecq\t`, `\tveclq\t`, `\tloc`, `\.SPACESHIP \([^,]+, [^,]+, -1\)`, `\.SPACESHIP \([^,]+, [^,]+, 1\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target int128`. Compiler options: `-O2 -march=z17 -fdump-tree-optimized`. Final checks: `scan-tree-dump-times \.SPACESHIP \([^,]+, [^,]+, -1\) 1 optimized`, `scan-tree-dump-times \.SPACESHIP \([^,]+, [^,]+, 1\) 1 optimized`, `scan-assembler-times \tvecq\t 1`, `scan-assembler-times \tveclq\t 1`, `scan-assembler-times \tloc 4`. Assembler or dump expectations mention `\tvecq\t`, `\tveclq\t`, `\tloc`, `\.SPACESHIP \([^,]+, [^,]+, -1\)`, `\.SPACESHIP \([^,]+, [^,]+, 1\)`.
