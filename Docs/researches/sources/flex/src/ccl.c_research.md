# Research: sources/flex/src/ccl.c

## Purpose
This file implements character-class operations for flex’s regex frontend: creating classes, adding members, negating classes, computing unions/differences, printing readable representations, and checking case-range ambiguity.

## Important APIs/data structures
- Core APIs: `ccladd`, `cclinit`, `cclnegate`, `ccl_set_diff`, `ccl_set_union`, and `list_character_set`.
- Helpers: `range_covers_case`, `reverse_case`, `has_case`.
- Uses global tables such as `ccltbl`, `cclmap`, `ccllen`, `cclng`, and `ccl_has_nl`.

## Control flow
- `cclinit()` allocates a new logical character class and expands global tables as needed.
- `ccladd()` checks for duplicates, tracks newline presence, and appends only to the most recently allocated class.
- Set-operations build new classes by iterating the whole character domain and testing membership.
- Printing helpers collapse contiguous runs into range syntax for diagnostics.

## Dependencies
- Depends on `flexdef.h` globals, allocation helpers, and character-display helpers like `readable_form`.

## Integration points
- Feeds later equivalence-class construction in `ecs.c` and DFA construction in `dfa.c`.
- Also supports human-readable debugging output for transition/backtracking reports.

## Risks
- The comment in `ccladd()` notes a structural limitation: expanding non-last classes would corrupt adjacent data.
- Full-domain set operations are simple but potentially quadratic if invariants changed to allow larger alphabets.

## Test/build signals
- Built-in debug dump helpers and ambiguity checks show this code supports both correctness and diagnostics during scanner generation.
