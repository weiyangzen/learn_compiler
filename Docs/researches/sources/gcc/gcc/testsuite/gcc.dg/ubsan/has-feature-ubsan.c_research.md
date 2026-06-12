# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/has-feature-ubsan.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It exercises sanitizer insertion, runtime error reporting, or optimizer interaction around undefined-behavior checks.

## Important APIs/data structures
Relevant macros: `FEAT`. Important called APIs: `FEAT`, `__has_feature`, `__has_extension`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test. Preprocessor-visible hooks include `FEAT`.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-fsanitize=undefined"`.
