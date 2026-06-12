# Research: sources/gcc/gcc/testsuite/gcc.dg/ifcvt-4.c

## Purpose
If-conversion optimization test for `ifcvt-4.c`, checking whether branches are converted to branchless form or otherwise preserved as expected.

## Important APIs/Data Structures
- Key entry points/functions: `foo`.
- Compiler builtins under test: `__builtin_expect`.

## Control Flow
The file is organized around `foo`. It uses 7 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-options "-fdump-rtl-ce1 -O2 --param max-rtl-if-conversion-insns=3 --param max-rtl-if-conversion-unpredictable-cost=100" `, `dg-additional-options "-misel" { target { powerpc*-*-* `, `dg-additional-options "-march=z196" { target { s390x-*-* `, `dg-additional-options "-mtune-ctrl=^one_if_conv_insn" { target { i?86-*-* x86_64-*-* `, `dg-skip-if "Multiple set if-conversion not guaranteed on all subtargets" { "arm*-*-* avr-*-* cris-*-* hppa*64*-*-* visium-*-*" riscv*-*-* msp430-*-* pru-*-* loongarch32-*-* `, `dg-skip-if "" { { sparc*-*-* `, and 2 more.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-options "-fdump-rtl-ce1 -O2 --param max-rtl-if-conversion-insns=3 --param max-rtl-if-conversion-unpredictable-cost=100" `, `dg-additional-options "-misel" { target { powerpc*-*-* `, `dg-additional-options "-march=z196" { target { s390x-*-* `, `dg-additional-options "-mtune-ctrl=^one_if_conv_insn" { target { i?86-*-* x86_64-*-* `, `dg-skip-if "Multiple set if-conversion not guaranteed on all subtargets" { "arm*-*-* avr-*-* cris-*-* hppa*64*-*-* visium-*-*" riscv*-*-* msp430-*-* pru-*-* loongarch32-*-* `, `dg-skip-if "" { { sparc*-*-* `, `dg-skip-if "" { "s390x-*-*" `, `dg-final { scan-rtl-dump "2 true changes made" "ce1" `.
- Size signal: 24 source line(s), 1 named function definition(s), 0 loop(s), 7 conditional(s).
- Builtin signal: `__builtin_expect` appears directly in the source, so the test reaches specific frontend or expansion hooks.
