# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-split-stack.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Attributes appear in the source, including `__strub__`, `__strub__ ("internal"`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `f`. `__attribute__`: calls `__strub__`, `g`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`; `dg-require-effective-target split_stack`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fsplit-stack"`; `dg-require-effective-target strub`; `dg-require-effective-target split_stack`; `dg-message "not eligible|requested"`; `dg-message "not eligible|requested"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-message "not eligible|requested"`; `dg-message "not eligible|requested"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fsplit-stack"`.
- Environment gating: `dg-require-effective-target strub`; `dg-require-effective-target split_stack`.
