# Research: sources/gcc/gcc/testsuite/gcc.dg/hwasan/nested-functions-2.c

## Purpose
HWAddressSanitizer regression for nested functions/trampolines, ensuring `nested-functions-2.c` compiles or runs with the sanitizer instrumentation expected by GCC.

## Important APIs/Data Structures
- Key entry points/functions: `main`.
- Notable macros/constants: `MAIN`.

## Control Flow
The file is organized around `main`. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `nested-functions-0.c`.
- Listed in-subset local dependencies: `sources/gcc/gcc/testsuite/gcc.dg/hwasan/nested-functions-0.c`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-require-effective-target hwaddress_exec `, `dg-shouldfail "hwasan" `, `dg-output "HWAddressSanitizer: tag-mismatch on address 0x\[0-9a-f\]*.*" `, `dg-output "WRITE of size 4 at 0x\[0-9a-f\]* tags: \[\[:xdigit:\]\]\[\[:xdigit:\]\]/00 \\(ptr/mem\\) in thread T0.*" `, `dg-output "Address 0x\[0-9a-f\]* is located in stack of thread T0.*" `, and 1 more.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-require-effective-target hwaddress_exec `, `dg-shouldfail "hwasan" `, `dg-output "HWAddressSanitizer: tag-mismatch on address 0x\[0-9a-f\]*.*" `, `dg-output "WRITE of size 4 at 0x\[0-9a-f\]* tags: \[\[:xdigit:\]\]\[\[:xdigit:\]\]/00 \\(ptr/mem\\) in thread T0.*" `, `dg-output "Address 0x\[0-9a-f\]* is located in stack of thread T0.*" `, `dg-output "SUMMARY: HWAddressSanitizer: tag-mismatch \[^\n\]*.*" `.
- Size signal: 28 source line(s), 1 named function definition(s), 0 loop(s), 0 conditional(s).
