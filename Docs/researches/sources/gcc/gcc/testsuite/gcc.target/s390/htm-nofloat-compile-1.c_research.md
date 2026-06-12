# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-nofloat-compile-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `htm-nofloat-compile-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down the `tbegin_nofloat` transactional mode and the backend restrictions it imposes on floating-point state. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O3 -march=zEC12 -mzarch`.

## Important APIs/data structures
Defined entry points include `foo`. The builtin surface is `__builtin_tbegin_nofloat`, `__builtin_tbegin_retry_nofloat`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `std`, `ld`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `std`, `ld`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_tbegin_nofloat`, `__builtin_tbegin_retry_nofloat` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=zEC12 -mzarch`. Final checks: `scan-assembler-not "std"`, `scan-assembler-not "ld"`. Assembler or dump expectations mention `std`, `ld`.
