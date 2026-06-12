# Research: sources/gcc/gcc/testsuite/gcc.dg/hwasan/nested-functions-0.c

## Purpose
HWAddressSanitizer regression for nested functions/trampolines, ensuring `nested-functions-0.c` compiles or runs with the sanitizer instrumentation expected by GCC.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `store`, `main`.

## Control Flow
The file is organized around `__attribute__`, `store`, `main`. It uses 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-require-effective-target hwaddress_exec `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-require-effective-target hwaddress_exec `.
- Size signal: 53 source line(s), 3 named function definition(s), 0 loop(s), 2 conditional(s).
