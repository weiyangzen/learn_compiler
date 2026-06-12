# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-apply3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Compiler builtins exercised directly: `__builtin_apply`.
- Attributes appear in the source, including `__strub__`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `apply_function`, `__builtin_apply`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict"`; `dg-require-effective-target strub`; `dg-error "in .strub. context"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "in .strub. context"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict"`.
- Environment gating: `dg-require-effective-target strub`.
