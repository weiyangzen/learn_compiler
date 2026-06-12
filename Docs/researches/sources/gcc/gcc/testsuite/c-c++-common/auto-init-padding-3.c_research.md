# Research: sources/gcc/gcc/testsuite/c-c++-common/auto-init-padding-3.c

## Purpose
To test that the compiler can fill all the paddings to zeroes for the structures when the auto variable is partially initialized, fully initialized, or not initialized for -ftrivial-auto-var-init=pattern. The test is expected to execute under DejaGnu rather than only compile. The interesting compiler surface is driven through builtins such as `__builtin_abort`, `__builtin_clear_padding`, `__builtin_memcmp`.

## Important APIs and Data Structures
- Functions under test: `foo`, `main`.
- Builtin entry points: `__builtin_abort`, `__builtin_clear_padding`, `__builtin_memcmp`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct test_packed`, `struct test_small_hole`, `struct test_aligned`, `struct test_big_hole`, `struct test_trailing_hole`.
- File-scope state worth noticing: `} p1;`; `} sh1;`; `struct test_aligned a1;`; `struct test_big_hole bh1;`.

## Control Flow
Each function declares automatic objects whose types, sizes, or attributes matter. The interesting path is compiler lowering into `.DEFERRED_INIT` or related padding-clearing operations, with only minimal executable logic around the declarations.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-ftrivial-auto-var-init=pattern" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/auto-init-padding-3.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `run`.
- Build options/signals: `/* { dg-options "-ftrivial-auto-var-init=pattern" } */`.
