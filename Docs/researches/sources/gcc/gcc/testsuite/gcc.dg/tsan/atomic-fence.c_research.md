# Research: sources/gcc/gcc/testsuite/gcc.dg/tsan/atomic-fence.c

## Purpose
This file is a ThreadSanitizer front-end or instrumentation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR sanitizer/97868.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Important called APIs: `__atomic_thread_fence`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-fsanitize=thread"`; `dg-warning`: `".atomic_thread_fence. is not supported with .-fsanitize=thread."`.
