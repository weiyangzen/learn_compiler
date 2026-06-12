# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-O2fni.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `f`.
- Attributes appear in the source, including `__strub__`.

## Control Flow
- Local function flow summary: `f`: mostly straight-line expressions/returns.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-O2 -fstrub=strict -fdump-rtl-expand -fno-inline -fno-stack-protector"`; `dg-require-effective-target strub`; `dg-final { scan-rtl-dump "strub_enter" "expand"`; `dg-final { scan-rtl-dump "strub_update" "expand"`; `dg-final { scan-rtl-dump "strub_leave" "expand"`; `dg-final { scan-rtl-dump-not "\[(\]call\[^\n\]*strub_leave.*\n\[(\]code_label" "expand"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-rtl-dump "strub_enter" "expand"`; `dg-final { scan-rtl-dump "strub_update" "expand"`; `dg-final { scan-rtl-dump "strub_leave" "expand"`; `dg-final { scan-rtl-dump-not "\[(\]call\[^\n\]*strub_leave.*\n\[(\]code_label" "expand"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O2 -fstrub=strict -fdump-rtl-expand -fno-inline -fno-stack-protector"`.
- Post-build checks: `dg-final { scan-rtl-dump "strub_enter" "expand"`; `dg-final { scan-rtl-dump "strub_update" "expand"`; `dg-final { scan-rtl-dump "strub_leave" "expand"`; `dg-final { scan-rtl-dump-not "\[(\]call\[^\n\]*strub_leave.*\n\[(\]code_label" "expand"`.
- Environment gating: `dg-require-effective-target strub`.
