# Research: sources/coccinelle/parsing_cocci/cocci_grep.ml

## Purpose
`cocci_grep.ml` provides two small utilities for textual prefiltering: matching a CNF-like regular-expression formula against a file, and heuristically splitting conjunction/disjunction atom sets into smaller groups. It is a grep-style helper rather than an AST transformer.

## Important APIs/Data Structures
The public functions are `interpret` and `split`. `interpret` operates on a pair `(big_regexp, regexps)` where the first regex is a broad prefilter and the second list tracks remaining clauses to satisfy. `split` works on `string list list` formulas and relies on helper routines `count_atoms`, `subset`, `flatten`, `extend`, and `indexify` to group related atoms by occurrence patterns.

## Control Flow
`interpret` opens the target file and scans line by line. A line that matches `big_regexp` is either enough to succeed in the simple one-regex case, or is used to partition remaining regex clauses until all have matched somewhere. `split` is more combinatorial: it counts atom frequency, seeds groups from unique atoms, then grows left and right result sets by repeatedly extending with clauses containing selected atoms and removing clauses already covered.

## Dependencies
The module depends on `Str` for regular expressions, `Common.union_set` for set-like list operations, and `Flag.UnreadableFile` for file-open failures. It has no direct dependency on the AST modules in this subset.

## Integration Points
This utility likely feeds early filtering or optimization stages that want to avoid full semantic matching when textual evidence is absent. Within the listed subset, it stands apart from the AST passes and integrates more naturally with command-line or search-oriented preprocessing.

## Risks
The matching logic is intentionally approximate in places. `interpret` treats regex satisfaction as line-based rather than full-file structural matching, and `split` uses heuristic grouping on plain string atoms, so its output is useful for optimization but not a correctness proof. Error handling is also narrow: unreadable files become exceptions rather than recoverable results.

## Test/Build Signals
The comments describe the expected CNF input form, which is the main contract to test. Useful coverage would include single-regex short-circuit behavior, multi-regex accumulation across multiple lines, and `split` behavior on formulas with unique atoms, shared atoms, and empty clauses.
