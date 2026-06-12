# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-builtins-compile-4.c

## Purpose
This file is a GCC testsuite diagnostic compile testcase named `htm-builtins-compile-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as A bug in the builtin definition made__builtin_tbeginc to have an integer return argument. Its main purpose is to lock down the S/390 hardware transactional memory builtins, constants, and restart/abort corner cases. The concrete callable surface in this file is `must_not_compile1`. Scenario-shaping options include `-O3 -march=zEC12 -mzarch`.

## Important APIs/data structures
Defined entry points include `must_not_compile1`. The builtin surface is `__builtin_tbeginc`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `must_not_compile1`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_tbeginc` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=zEC12 -mzarch`.
