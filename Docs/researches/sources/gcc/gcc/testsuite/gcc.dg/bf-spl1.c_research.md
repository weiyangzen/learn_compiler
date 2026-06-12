# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-spl1.c

## Purpose

This test is a runtime-facing check for GCC's bit-field packing and splitting behavior. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `pack_d`, `main`, `foo`.

- Important data structures and declarations: types/decls `typedef fractype`, `typedef halffractype`, `typedef FLO_type`, `typedef intfrac`, `typedef foo`, top-level objects `long long foo`, `long long x`.

- Compiler-facing APIs/features: attributes `mode`, `packed`.

## Control Flow

Execution starts in `main`. The entry point drives helper routines such as `pack_d`, `foo` before checking invariants with `abort`/`__builtin_abort` or return values.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `mode`, `packed`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Directive mix: `dg-do` x1, `dg-options` x1.
