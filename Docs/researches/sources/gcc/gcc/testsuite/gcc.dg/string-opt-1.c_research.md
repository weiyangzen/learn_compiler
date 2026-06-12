# Research: sources/gcc/gcc/testsuite/gcc.dg/string-opt-1.c

## Purpose
Checks that wrappers around builtin memcpy/mempcpy preserve return-value semantics and still lower to assembler calls with the expected names.

## Important APIs/Data Structures
Local helpers/functions under test: `__attribute__`, `run_test`, `main`. Key macros or compile-time helpers: `SIZE`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file. Builtin-facing touchpoints include `__builtin_abort`, `__builtin_malloc`, `__builtin_memcpy`, `__builtin_mempcpy`, `__builtin_strlen`. Assembler scans make the backend code shape part of the contract.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O2" } */ /* { dg-final { scan-assembler "mempcpy" } } */ /* { dg-final { scan-assembler "memcpy" } } */
