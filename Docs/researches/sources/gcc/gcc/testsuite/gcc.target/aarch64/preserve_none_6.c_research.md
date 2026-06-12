# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/preserve_none_6.c

## Purpose
- ABI and calling-convention validation for `[[gnu::preserve_none]]`. It centers on top-level functions `main`; key operations through `va_start`, `va_arg`, `va_end`.

## Important APIs/Data Structures
- Defined entry points: `main`
- Referenced external or forward-declared functions: `va_start`, `va_end`
- Compiler builtins or ACLE intrinsics under test: `va_start`, `va_arg`, `va_end`
- Attributes or ABI markers: `gnu::preserve_none, gnu::noinline, gnu::noclone`

## Control Flow
- Function flow is mostly straight-line with 3 conditional branches, 1 explicit loop, 1 inline-assembly site; test success is determined by compile results or emitted code shape rather than rich runtime state.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Direct includes: `stdarg.h`, `stdio.h`
- Harness-supplied build flags: `{ dg-options "-O2 -std=gnu23" }`
- Referenced call targets or helper APIs: `va_start`, `va_arg`, `va_end`, `preserve_none_va_func`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `gnu::preserve_none, gnu::noinline, gnu::noclone`.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 -std=gnu23" }`
- The source contains 5 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
