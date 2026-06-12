# Research: sources/gcc/gcc/testsuite/c-c++-common/tls-attr-le-pic.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets thread-local storage model selection under specific ABI and code-generation modes.

## Important APIs/Data Structures
- Locally defined functions: `foo`.
- Attributes appear in the source, including `tls_model ("local-exec"`.

## Control Flow
- Local function flow summary: `foo`: mostly straight-line expressions/returns.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target fpic`; `dg-require-effective-target tls`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-require-effective-target fpic`; `dg-require-effective-target tls`; `dg-options "-O2 -fpic -fdump-ipa-whole-program"`; `dg-final { scan-ipa-dump "Varpool flags: tls-local-exec" "whole-program"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump "Varpool flags: tls-local-exec" "whole-program"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O2 -fpic -fdump-ipa-whole-program"`.
- Post-build checks: `dg-final { scan-ipa-dump "Varpool flags: tls-local-exec" "whole-program"`.
- Environment gating: `dg-require-effective-target fpic`; `dg-require-effective-target tls`.
