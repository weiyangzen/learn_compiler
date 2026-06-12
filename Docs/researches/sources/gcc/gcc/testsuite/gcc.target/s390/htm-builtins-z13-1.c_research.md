# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-builtins-z13-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `htm-builtins-z13-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Verify if VRs are saved and restored. Its main purpose is to lock down the S/390 hardware transactional memory builtins, constants, and restart/abort corner cases. The concrete callable surface in this file is `__attribute__`, `__builtin_tbegin`, `main`. Scenario-shaping options include `-O3 -march=z13 -mzarch`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `__builtin_tbegin`, `main`. Important local data structures include typedefs `v4si`. The builtin surface is `__builtin_tbegin`, `__builtin_tabort`, `__builtin_tend`, `__builtin_abort`. GCC attributes participating in semantics include `vector_size`, `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `if` condition(s), 1 `return` site(s). Named functions participating directly are `__attribute__`, `__builtin_tbegin`, `main`.

## Dependencies
DejaGNU drives it with mode `run`. Target gating depends on effective-target checks such as `s390_vx`. Compiler-option dependencies include `-O3 -march=z13 -mzarch`. It also depends on GCC correctly parsing attributes such as `vector_size`, `noinline`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_tbegin`, `__builtin_tabort`, `__builtin_tend`, `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `vector_size`, `noinline` is part of the integration surface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run`. Target gates: `s390_vx`. Compiler options: `-O3 -march=z13 -mzarch`.
