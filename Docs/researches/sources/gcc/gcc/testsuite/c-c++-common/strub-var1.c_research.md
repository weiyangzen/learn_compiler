# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-var1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Named data structures in local text: structs `s`; typedefs `strub_int`.
- Attributes appear in the source, including `strub`, `vector_size (4 * sizeof (int`.

## Control Flow
- Local function flow summary: `__attribute__`: mostly straight-line expressions/returns. `__attribute__`: mostly straight-line expressions/returns. `__attribute__`: calls `vector_size`. `__attribute__`: mostly straight-line expressions/returns.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-require-effective-target strub`; `dg-message "incompatible|invalid conversion"`; `dg-warning "does not apply to elements"`; `dg-warning "does not apply to elements"`; `dg-warning "does not apply to fields"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-message "incompatible|invalid conversion"`; `dg-warning "does not apply to elements"`; `dg-warning "does not apply to elements"`; `dg-warning "does not apply to fields"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Environment gating: `dg-require-effective-target strub`.
