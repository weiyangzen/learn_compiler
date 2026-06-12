# Research: sources/gcc/gcc/testsuite/gcc.dg/array-init-1.c

## Purpose
Test that both arrays are initialized by store_by_pieces. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: void foo(void); void bar(void). Named structs/unions/enums referenced: struct A. External interfaces referenced: extern void baz (struct A *).

## Control Flow
Defines 2 function(s): foo, bar.

## Dependencies
Compiler-specific dependencies: GCC builtins. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-O2" } */ | /* { dg-options "-O2 -mtune=i686" { target { { i?86-*-* x86_64-*-* } && ia32 } } } */ | /* { dg-final { scan-assembler-not "abcdefghi" { target i?86-*-* x86_64-*-* ia64-*-* } } } */ | /* { dg-final { scan-assembler-times "7017280452245743464\|7523094288207667809\|6867666564636261\|1684234849\|64636261" 2 { target i?86-*-* x86_64-*-* ia64-*-* } } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=2, target-requirements=0, option-blocks=2, skip-rules=0.
