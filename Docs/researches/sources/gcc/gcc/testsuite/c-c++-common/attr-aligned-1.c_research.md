# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-aligned-1.c

## Purpose
PR c++/65690. The test is expected to execute under DejaGnu rather than only compile. The interesting compiler surface is driven through builtins such as `__builtin_abort`.

## Important APIs and Data Structures
- Functions under test: `main`.
- Builtin entry points: `__builtin_abort`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct S`.
- File-scope state worth noticing: `struct S { T s; };`.

## Control Flow
Execution is single-entry through `main`, with the body arranged to hit the exact builtin, library call, or undefined behavior pattern this testsuite case cares about.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-aligned-1.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `run`.
