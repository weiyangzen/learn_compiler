# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_32.c

## Purpose
Runtime aliasing regression with packed `may_alias` overlays, partial-word stores, and disabled DSE to preserve the exact tested store pattern. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `test`, `foo`, `bar`, `baz`, `qux`, `corge`, `garply`, `main`. Important data structures/types: `__attribute__`, `S`, `T`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-tree-dse" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps. Builtin-facing touchpoints include `__builtin_abort`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fno-tree-dse" } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
