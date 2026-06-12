# Research: sources/gcc/gcc/testsuite/gcc.target/s390/signbit-5.c

## Purpose
This file is a GCC testsuite runtime testcase named `signbit-5.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as ** signbit_longdouble_reg: ** ld %f0,0(%r2);ld %f2,8+0(%r2) ** lgdr (%r[0-9]+),%f0 ** srlg %r2,\1,63 ** br %r14. Its main purpose is to lock down the `signbit` helper patterns across floating-point modes and storage forms. The concrete callable surface in this file is `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`. Scenario-shaping options include `-O2 -march=z14 -save-temps`.

## Important APIs/data structures
Defined entry points include `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`. The builtin surface is `__builtin_signbit`, `__builtin_infl`, `__builtin_nanl`. GCC attributes participating in semantics include `noipa`. Included headers contributing declarations or target intrinsics are `"signbit.h"`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `return` site(s). Named functions participating directly are `signbit_longdouble_reg`, `signbit_longdouble_mem`, `main`.

## Dependencies
DejaGNU drives it with mode `run target lp64`. Compiler-option dependencies include `-O2 -march=z14 -save-temps`. Source-level include dependencies are `"signbit.h"`. It also depends on GCC correctly parsing attributes such as `noipa`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_signbit`, `__builtin_infl`, `__builtin_nanl` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noipa` is part of the integration surface. Local fixture headers or fragments such as `"signbit.h"` tie it to sibling tests in the same directory.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run target lp64`. Compiler options: `-O2 -march=z14 -save-temps`.
