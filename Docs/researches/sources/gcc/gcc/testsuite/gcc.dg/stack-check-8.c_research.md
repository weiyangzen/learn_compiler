# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-8.c

## Purpose
Expands stack-clash coverage to fixed locals, VLAs, nested VLA scopes, vector arguments, and call-preserved vector state so probing works across varied frame shapes. These tests exercise stack clash protection decisions across fixed frames, VLAs, call-heavy frames, and RTL dump annotations.

## Important APIs/Data Structures
Local helpers/functions under test: `foo`, `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, ....

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target supports_stack_clash_protection } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fstack-clash-protection -Wno-psabi -fno-optimize-sibling-calls --param stack-clash-protection-probe-interval=12 --param stack-clash-protection-guard-size=12" } */

## Integration Points
Primary integration point: stack-clash protection logic in frame layout and prologue/epilogue generation.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fstack-clash-protection -Wno-psabi -fno-optimize-sibling-calls --param stack-clash-protection-probe-interval=12 --param stack-clash-protection-guard-size=12" } */ /* { dg-require-effective-target supports_stack_clash_protection } */
