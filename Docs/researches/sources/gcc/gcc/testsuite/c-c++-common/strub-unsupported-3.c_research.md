# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-unsupported-3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `m`.
- Attributes appear in the source, including `__strub__`, `__strub__ ("internal"`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `s`. `__attribute__`: calls `__strub__`, `t`. `m`: calls `s`, `t`.

## Dependencies
- Target/harness gating appears via directives such as `dg-message "not eligible|requested" "" { target { ! strub`; `dg-message "not eligible|requested" "" { target { ! strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-message "not eligible|requested" "" { target { ! strub`; `dg-message "not eligible|requested" "" { target { ! strub`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-message "not eligible|requested" "" { target { ! strub`; `dg-message "not eligible|requested" "" { target { ! strub`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
