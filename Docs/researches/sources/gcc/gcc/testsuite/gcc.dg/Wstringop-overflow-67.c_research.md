# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-67.c

## Purpose
PR middle-end/100571 - bogus -Wstringop-overflow with VLA of elements larger than byte It exercises `access` attribute contracts, trailing/flexible array members, allocated object size tracking within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `access`, `fro`, `fwo`, `frw`, `alloca_ro`, `alloca`, `alloca_wo`, `alloca_rw`, `calloc_ro`, `calloc`, `calloc_wo`
- Local test entry points: `alloca_ro`, `alloca_wo`, `alloca_rw`, `calloc_ro`, `calloc_wo`, `calloc_rw`, `malloc_ro`, `malloc_wo`, `malloc_rw`, `vla_ro`, `vla_wo`, `vla_rw`
- Attributes/macros steering analysis: `access (read_only, 1, 2`, `access (write_only, 1, 2`, `access (read_write, 1, 2`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `alloca`, `calloc`, `malloc`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.

## Risks
- Risk centers on future changes to GCC object-size inference altering either the chosen warning class or the exact offset/size wording expected by the test.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 0 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `alloca_ro`, `alloca_wo`, `alloca_rw`, `calloc_ro`, `calloc_wo`, `calloc_rw`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
