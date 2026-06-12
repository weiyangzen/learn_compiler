# Research: sources/gcc/gcc/testsuite/c-c++-common/tls-attr-common.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets thread-local storage model selection under specific ABI and code-generation modes.

## Important APIs/Data Structures
- Locally defined functions: `foo`.
- Attributes appear in the source, including `common`.

## Control Flow
- Local function flow summary: `foo`: mostly straight-line expressions/returns.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target pie`; `dg-require-effective-target tls`; `dg-additional-options "-fPIE" { target { ! { i?86-*-* x86_64-*-*`; `dg-additional-options "-mno-direct-extern-access" { target { i?86-*-* x86_64-*-*`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-require-effective-target pie`; `dg-require-effective-target tls`; `dg-options "-O2 -fdump-ipa-whole-program"`; `dg-additional-options "-fPIE" { target { ! { i?86-*-* x86_64-*-*`; `dg-additional-options "-mno-direct-extern-access" { target { i?86-*-* x86_64-*-*`; `dg-final { scan-ipa-dump "Varpool flags: tls-initial-exec" "whole-program"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump "Varpool flags: tls-initial-exec" "whole-program"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O2 -fdump-ipa-whole-program"`; `dg-additional-options "-fPIE" { target { ! { i?86-*-* x86_64-*-*`; `dg-additional-options "-mno-direct-extern-access" { target { i?86-*-* x86_64-*-*`.
- Post-build checks: `dg-final { scan-ipa-dump "Varpool flags: tls-initial-exec" "whole-program"`.
- Environment gating: `dg-require-effective-target pie`; `dg-require-effective-target tls`.
