# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-usage-2.c

## Purpose
Exercises `-Wstack-usage` diagnostics for small, large, dynamically realigned, and VLA-based frames. These tests focus on user-visible stack accounting rather than program behavior, checking emitted usage metadata and warnings.

## Important APIs/Data Structures
The file is intentionally small; its main interfaces are the local test function(s), DG directives, and any builtin/library calls used to expose optimizer behavior.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target untyped_assembly } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-Wstack-usage=512" } */

## Integration Points
Primary integration point: stack-usage reporting and warning emission from target back ends. Builtin-facing touchpoints include `__builtin_apply`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-Wstack-usage=512" } */ /* { dg-require-effective-target untyped_assembly } */
