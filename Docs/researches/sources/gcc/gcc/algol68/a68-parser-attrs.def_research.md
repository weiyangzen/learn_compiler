# Research: sources/gcc/gcc/algol68/a68-parser-attrs.def

## Purpose
This file is the canonical attribute inventory for Algol 68 parse-tree nodes. It defines each node kind through `A68_ATTR(name, "description")` entries and supplies the human-readable text used in diagnostics and debug dumps.

## Important APIs/data structures
- The file itself is declarative rather than executable. Its central interface is the repeated `A68_ATTR(...)` macro invocation pattern.
- Each entry couples a symbolic parser attribute such as `ASSIGNATION`, `DECLARER`, or `FORMAT_ITEM_A` with a display string such as `"assignation"` or `"format item-A"`.
- The dataset spans tokens, nonterminals, declarations, clauses, formatting constructs, and error placeholders, making it the shared vocabulary for the parser.

## Control flow
- There is no runtime control flow in this file.
- Build-time consumers are expected to include or preprocess this file with `A68_ATTR` defined to generate enums, lookup tables, attribute-name helpers, or documentation artifacts.
- A file-level comment requires entries to remain alphabetically sorted, indicating that downstream generation or review depends on deterministic ordering.

## Dependencies
- Depends on external macro consumers that define `A68_ATTR` before inclusion.
- The descriptions are explicitly intended for diagnostic phrases like `near ATT`, so the strings are coupled to error-reporting and debug-print code elsewhere in the Algol 68 front end.

## Integration points
- `a68_attribute_name(...)` style helpers used by parser diagnostics and debug code are almost certainly generated from or synchronized with this table.
- `a68-parser-bottom-up.cc` and `a68-parser-debug.cc` rely on stable attribute naming when formatting errors and parse-tree dumps.
- Any addition of new parse node kinds in reduction code needs a matching entry here to keep diagnostics and introspection coherent.

## Risks
- If an attribute used in parser code is missing here, generation or compilation of attribute-name infrastructure can break.
- If the textual description is vague or grammatically awkward, diagnostics become harder to interpret because the strings are inserted directly into user-facing messages.
- Reordering without preserving alphabetical discipline increases maintenance cost and may hide accidental duplicates or omissions during review.

## Test/build signals
- The main build signal is successful preprocessing/compilation of whichever translation units include this file with `A68_ATTR` defined.
- Runtime signal is the quality and consistency of attribute names in parse-tree dumps and diagnostics.
- Useful checks would validate that every parser attribute has exactly one entry, ordering stays alphabetical, and representative diagnostics render the expected phrases.
