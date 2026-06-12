# Research: sources/gcc/gcc/testsuite/gcc.target/s390/narrow-logical-op-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `narrow-logical-op-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as *********************************** * Storage-and-Immediate Operations * ***********************************. Its main purpose is to lock down narrow logical operations and whether width-truncation combines cleanly with target instructions. The concrete callable surface in this file is `and_char`, `and_char_v`, `and_short`, `and_short_v`, `and_int`, `and_int_v`, `and_long`, `and_long_v`, `ior_char`, `ior_char_v`, `ior_short`, `ior_short_v`, and 48 more. Scenario-shaping options include `-O2 -march=z9-109`.

## Important APIs/data structures
Defined entry points include `and_char`, `and_char_v`, `and_short`, `and_short_v`, `and_int`, `and_int_v`, `and_long`, `and_long_v`, `ior_char`, `ior_char_v`, `ior_short`, `ior_short_v`, `ior_int`, `ior_int_v`, and 46 more.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `and_char`, `and_char_v`, `and_short`, `and_short_v`, `and_int`, `and_int_v`, `and_long`, `and_long_v`, `ior_char`, `ior_char_v`, `ior_short`, `ior_short_v`, `ior_int`, `ior_int_v`, and 46 more. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `**`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O2 -march=z9-109`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `**`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O2 -march=z9-109`. Final checks: `check-function-bodies "**" "" ""`. Assembler or dump expectations mention `**`.
