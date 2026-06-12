# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-callable1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.
- Most of the effective test logic is delegated through preprocessor inclusion rather than local executable code.

## Important APIs/Data Structures
- Preprocessor macros: `OMIT_IMPERMISSIBLE_CALLS`.

## Control Flow
- Control flow is mostly preprocessor-driven: the translation unit sets directives/macros and then includes other source fragments.

## Dependencies
- Local includes: `strub-callable2.c` (also listed).
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict"`; `dg-require-effective-target strub`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict"`.
- Environment gating: `dg-require-effective-target strub`.
