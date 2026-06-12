# Research: sources/gcc/gcc/gsstruct.def

## Purpose
This file is a declarative table of GIMPLE statement structure kinds. It is used through repeated macro expansion to define the `gimple_statement_structure_enum`-style metadata and related generated code elsewhere in GCC.

## Important APIs/Data Structures
- Single macro contract: `DEFGSSTRUCT(GSS enum value, concrete structure type, has-tree-operands)`.
- Entries cover the base GIMPLE layout families and specialized subclasses such as:
  - `GSS_BASE`
  - `GSS_WITH_OPS`
  - `GSS_CALL`
  - `GSS_PHI`
  - EH-related nodes
  - OMP-related nodes
  - `GSS_TRANSACTION`
- The third macro argument records whether the structure carries tree operands inline.

## Control Flow
There is no executable control flow in this file. Instead, build-time inclusion sites define `DEFGSSTRUCT` differently and then include this `.def` file to generate enums, unions, trait tables, or switch data in a single-source-of-truth style. Each line therefore participates in metaprogramming rather than runtime logic.

## Dependencies
- Depends on inclusion by other GCC implementation files that define `DEFGSSTRUCT` before including the file.
- The structure names listed here must match actual GIMPLE structure types declared elsewhere.

## Integration Points
- Central integration point for GIMPLE IR layout metadata.
- Any code that needs to know the mapping between structure tags and concrete `gimple_statement_*` storage uses expansions derived from this list.
- Changes here ripple into low-level GIMPLE allocation, casting, operand handling, and IR introspection code.

## Risks
- The file is tiny but high-impact: reordering, renaming, or mismatching entries can silently desynchronize generated enums and concrete storage layouts.
- The `has-tree-operands` flag affects how generic operand-handling code treats a structure, so an incorrect boolean would have broad semantic consequences.

## Test/Build Signals
- No direct tests; failures usually surface as compile-time breakage or deep IR misuse elsewhere.
- The macro-table format and comments make it clear this file is part of GCC's generated-definition pattern, where correctness is primarily enforced by successful inclusion and downstream compiler behavior.
