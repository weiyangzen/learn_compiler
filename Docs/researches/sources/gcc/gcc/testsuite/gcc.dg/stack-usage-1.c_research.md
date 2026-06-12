# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-usage-1.c

## Purpose
Validates that `-fstack-usage` emits a `.su` entry matching the target-specific frame size that back ends actually use. These tests focus on user-visible stack accounting rather than program behavior, checking emitted usage metadata and warnings.

## Important APIs/Data Structures
Local helpers/functions under test: `usage`. Key macros or compile-time helpers: `SIZE`, `SIZE`, `SIZE`, `SIZE`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-skip-if "" { nvptx-*-* } } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-fstack-usage -fno-stack-protector" } */

## Integration Points
Primary integration point: stack-usage reporting and warning emission from target back ends. The generated `.su` side file is also part of the observable interface.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. The long target-specific `SIZE` matrix must stay synchronized with backend calling-convention changes or the reported expected size becomes stale.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-fstack-usage -fno-stack-protector" } */ /* { dg-skip-if "" { nvptx-*-* } } */ /* { dg-final { scan-stack-usage "foo\t\(256|264\)\tstatic" } } */ /* { dg-final { cleanup-stack-usage } } */
