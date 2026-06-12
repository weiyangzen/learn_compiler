# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-indcall3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `f`.
- Attributes appear in the source, including `__strub__`.

## Control Flow
- Local function flow summary: `f`: calls `ptr`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict -fdump-ipa-strub"`; `dg-require-effective-target strub`; `dg-final { scan-ipa-dump "strub_enter" "strub"`; `dg-final { scan-ipa-dump "(0, 0, &\.strub\.watermark\.\[0-9\]\+, 1, 1)" "strub"`; `dg-final { scan-ipa-dump "strub_leave" "strub"`; `dg-final { scan-ipa-dump-not "strub_update" "strub"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump "strub_enter" "strub"`; `dg-final { scan-ipa-dump "(0, 0, &\.strub\.watermark\.\[0-9\]\+, 1, 1)" "strub"`; `dg-final { scan-ipa-dump "strub_leave" "strub"`; `dg-final { scan-ipa-dump-not "strub_update" "strub"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict -fdump-ipa-strub"`.
- Post-build checks: `dg-final { scan-ipa-dump "strub_enter" "strub"`; `dg-final { scan-ipa-dump "(0, 0, &\.strub\.watermark\.\[0-9\]\+, 1, 1)" "strub"`; `dg-final { scan-ipa-dump "strub_leave" "strub"`; `dg-final { scan-ipa-dump-not "strub_update" "strub"`.
- Environment gating: `dg-require-effective-target strub`.
