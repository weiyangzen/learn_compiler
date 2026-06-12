# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/preserve_none_3.c

## Purpose
- ABI and calling-convention validation for `[[gnu::preserve_none]]`; the source comment describes it as clobber all the registers to check they are correctly marked live at the start.. It centers on top-level functions `main`.

## Important APIs/Data Structures
- Defined entry points: `main`
- Attributes or ABI markers: `gnu::preserve_none, gnu::noinline,
    gnu::noipa`

## Control Flow
- Function flow is mostly straight-line with 2 conditional branches, 2 inline-assembly sites; test success is determined by compile results or emitted code shape rather than rich runtime state.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -std=gnu23" }`
- Referenced call targets or helper APIs: `no_arg_stack_use_callee`, `arg_stack_use_callee`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `gnu::preserve_none, gnu::noinline,
    gnu::noipa`.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 -std=gnu23" }`
- The source contains 5 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
