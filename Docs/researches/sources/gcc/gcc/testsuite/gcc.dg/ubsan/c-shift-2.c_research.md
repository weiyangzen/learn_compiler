# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/c-shift-2.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on none of the following should pass..

## Important APIs/data structures
Defined functions or entrypoints: `foo`, `bar`.

## Control flow
The primary definitions are `foo`, `bar`. Selection logic is expressed through a switch-like dispatch pattern.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-fsanitize=shift -w"`; `dg-error`: `"case label does not reduce to an integer constant"`.
