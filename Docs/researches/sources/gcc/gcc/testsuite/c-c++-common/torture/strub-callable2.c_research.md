# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-callable2.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `var_user`, `icallable`, `iinternal`, `idisabled`, `ivar_user`.
- Preprocessor macros: `CALLS_GOOD_FOR_STRUB_CONTEXT`, `CALLS_GOOD_FOR_NONSTRUB_CONTEXT`, `CALLS_GOOD_FOR_EITHER_CONTEXT`.
- Attributes appear in the source, including `__strub__ ("callable"`, `__strub__ ("internal"`, `__strub__ ("at-calls"`, `__strub__ ("disabled"`, `__strub__`, `__always_inline__, __strub__ ("callable"`, `__always_inline__, __strub__ ("internal"`, `__always_inline__, __strub__ ("at-calls"`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `__strub__`, `i_callable`. `__attribute__`: calls `__strub__`, `i_internal`. `__attribute__`: calls `__strub__`, `i_at_calls`. `__attribute__`: calls `__strub__`, `i_disabled`. `__attribute__`: calls `i_var_user`. `__attribute__`: if x1; calls `__strub__`, `callable`, `CALLS_GOOD_FOR_STRUB_CONTEXT`. `__attribute__`: if x1; calls `__strub__`, `internal`, `CALLS_GOOD_FOR_STRUB_CONTEXT`. `__attribute__`: if x1; calls `__strub__`, `at_calls`, `CALLS_GOOD_FOR_STRUB_CONTEXT`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict"`; `dg-require-effective-target strub`; `dg-error "in non-.strub. context"`; `dg-error "in non-.strub. context"`; `dg-error "in non-.strub. context"`; `dg-error "in .strub. context"`; `dg-error "in .strub. context"`; ....
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "in non-.strub. context"`; `dg-error "in non-.strub. context"`; `dg-error "in non-.strub. context"`; `dg-error "in .strub. context"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict"`.
- Environment gating: `dg-require-effective-target strub`.
