# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-strict1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `g`, `f`.
- Attributes appear in the source, including `__strub__`, `__always_inline__`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `h`. `g`: calls `h`. `f`: calls `g`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict -fdump-ipa-strubm"`; `dg-require-effective-target strub`; `dg-error "calling non-.strub."`; `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "calling non-.strub."`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict -fdump-ipa-strubm"`.
- Post-build checks: `dg-final { scan-ipa-dump-times "strub \[(\]" 3 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]inlinable\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]at-calls-opt\[)\]" 1 "strubm"`; `dg-final { scan-ipa-dump-times "strub \[(\]internal\[)\]" 1 "strubm"`.
- Environment gating: `dg-require-effective-target strub`.
