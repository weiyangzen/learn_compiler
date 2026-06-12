# Research: sources/gcc/gcc/spellcheck.cc

## Purpose
Implements GCC’s edit-distance and “best suggestion” logic for strings, including case-aware costs and adjacent transposition support.

## Important APIs/Data Structures
- `get_edit_distance(const char *, int, const char *, int)` is the core dynamic-programming routine.
- `get_edit_distance(const char *, const char *)` is the null-terminated convenience wrapper.
- `find_closest_string` evaluates candidate vectors with `best_match<const char *, const char *>`.
- `get_edit_distance_cutoff` computes the maximum distance still considered meaningful.
- Constants `case_cost` and `base_cost` define the scoring model.

## Control Flow
The core routine handles empty-string fast paths first, then allocates three DP rows and iterates target characters outermost and source characters innermost. Each cell considers deletion, insertion, substitution, and restricted Damerau transposition, with case-only differences priced lower than other edits. `find_closest_string` streams candidates through `best_match`, and `get_edit_distance_cutoff` scales the acceptance threshold from the longer string length while being stricter than older GCC behavior.

## Dependencies
Uses standard algorithm helpers via `INCLUDE_ALGORITHM`, GCC support headers, `tree.h` for some clients, and `selftest.h` for validation.

## Integration Points
This is the generic engine used directly for plain strings and indirectly through template traits for identifiers and other string-like GCC types. Diagnostics can reuse one distance model across command-line options, identifiers, and macro names.

## Risks
The routine uses heap allocation on every distance computation, which is simple but can be expensive if called at very high frequency. It implements optimal-string-alignment distance, not the full Damerau-Levenshtein metric, so triangle inequality does not hold and some edit paths are intentionally approximated. Suggestion suppression is heuristic and may hide matches that a human would consider acceptable.

## Test/Build Signals
`spellcheck_cc_tests` exercises symmetry, expected distances, cutoff conservatism, meaningful-vs-meaningless suggestion filtering, candidate ordering edge cases, transposition wins, and metric-like sanity properties.
