# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-pr113681.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `bat`.
- Attributes appear in the source, including `strub ("internal"), always_inline`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `strub`, `inl_int_ali`. `bat`: calls `inl_int_ali`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=relaxed -fbranch-probabilities"`; `dg-require-effective-target strub`; `dg-error "context"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "context"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=relaxed -fbranch-probabilities"`.
- Environment gating: `dg-require-effective-target strub`.
