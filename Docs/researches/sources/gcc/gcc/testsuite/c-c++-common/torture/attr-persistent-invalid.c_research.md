# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/attr-persistent-invalid.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets section-placement attributes and the resulting runtime/linker-visible behavior.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`, `foo`.
- Attributes appear in the source, including `persistent`, `section ("mysection"), persistent`, `persistent, section ("mysection"`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `persistent_fn`. `__attribute__`: calls `section`. `__attribute__`: calls `section`. `__attribute__`: mostly straight-line expressions/returns. `__attribute__`: mostly straight-line expressions/returns. `foo`: for x1; calls `__attribute__`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target persistent`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-require-effective-target persistent`; `dg-options "-Wattributes"`; `dg-warning "ignoring 'persistent' attribute not set on a variable"`; `dg-warning "because it conflicts with attribute"`; `dg-warning "because it conflicts with attribute"`; `dg-warning "ignoring 'persistent' attribute set on const variable"`; `dg-warning "ignoring 'persistent' attribute set on uninitialized variable"`; ....
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-warning "ignoring 'persistent' attribute not set on a variable"`; `dg-warning "because it conflicts with attribute"`; `dg-warning "because it conflicts with attribute"`; `dg-warning "ignoring 'persistent' attribute set on const variable"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-Wattributes"`.
- Environment gating: `dg-require-effective-target persistent`.
