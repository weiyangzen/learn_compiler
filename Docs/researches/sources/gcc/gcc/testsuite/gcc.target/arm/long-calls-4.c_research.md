# Research: sources/gcc/gcc/testsuite/gcc.target/arm/long-calls-4.c

## Purpose
This file acts as a compile-time code-generation regression check validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: ID, EXTERN_CALL, STATIC_CALL.
Externally referenced calls or builtin-like entry points: section, REMOTE_CALL, DO_TESTS_SECTION, TEST, DO_TESTS_CALL_ATTR.
Macro surface used by the test: section, weak, noinline, long_call, short_call, REMOTE_CALL, EXTERN_CALL, STATIC_CALL, DO_TESTS_SECTION, DO_TESTS_CALL_ATTR.

## Control Flow
Primary control flow is split across: `ID`, `EXTERN_CALL`, `STATIC_CALL`.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1, `dg-final` x49.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.

## Test/Build Signals
Primary harness action: `dg-do compile { target { arm32 && fpic } }`.
Build knobs are encoded directly in the source via: `dg-options "-O2 -fpic -mlong-calls"`.
Pass/fail is determined through negative assembler scans, positive assembler scans.
There are 49 `dg-final` assertions in this file.
