# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-relaxed1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.
- Most of the effective test logic is delegated through preprocessor inclusion rather than local executable code.

## Important APIs/Data Structures
- The file exposes little local API surface; its main interface is through testsuite directives and any included sibling source fragments.

## Control Flow
- Control flow is mostly preprocessor-driven: the translation unit sets directives/macros and then includes other source fragments.

## Dependencies
- Local includes: `strub-strict1.c` (also listed).
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=relaxed -fdump-ipa-strubm -fdump-ipa-strub"`; `dg-require-effective-target strub`; `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strub"`; ....
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strub"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strub"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=relaxed -fdump-ipa-strubm -fdump-ipa-strub"`.
- Post-build checks: `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strub"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strub"`; `dg-final { scan-ipa-dump-times "strub \[(\]wrapped\[)\]" 1 "strub"`; `dg-final { scan-ipa-dump-times "strub \[(\]wrapper\[)\]" 1 "strub"`.
- Environment gating: `dg-require-effective-target strub`.
