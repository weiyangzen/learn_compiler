# Research: sources/coccinelle/parsing_c/parsing_recovery_c.ml

## Purpose
This module implements parser error recovery by skipping ahead to synchronization points after a parse failure. Its goal is to let the parser continue producing later top-level elements instead of aborting on the first malformed region.

## Important APIs/Data Structures
- `find_next_synchro`: public recovery function returning `(already_passed, remaining)` token lists.
- Internal helpers: `is_defined_passed_bis`, `find_next_synchro_define`, `find_next_synchro_orig`.
- Uses `Token_helpers` predicates such as `is_not_comment`, `is_start_of_something`, and source-position accessors.

## Control Flow
- `find_next_synchro` first inspects the already-passed region. If it looks like the parser was inside a `#define`, recovery delegates to `find_next_synchro_define`.
- Otherwise it trims the prefix until a `{` or `#define` boundary and then scans with `find_next_synchro_orig`.
- `find_next_synchro_orig` synchronizes on:
  - a column-0 `}` from original source, optionally consuming a following `;` or `ident ;` trailer;
  - or any column-0 token considered the start of a new top-level construct.
- On EOF it reports recovery failure and returns the accumulated tokens.

## Dependencies
- Uses `Common`, `Token_helpers`, `Parser_c`, `Ast_c`, and `Flag_parsing_c` logging wrappers.

## Integration Points
- `parse_c.ml` invokes `find_next_synchro` inside `get_one_elem` whenever `Parser_c.celem` raises.
- The returned token split is fed back into the mutable token state for subsequent parse attempts.

## Risks
- Synchronization is indentation- and token-shape-based, so malformed macro expansions or unusual formatting can shift recovery boundaries.
- The code comments explicitly warn about over-consuming tokens when braces are unbalanced across ifdef branches.
- Recovery must always make progress; otherwise the parser could loop on the same region.

## Test/Build Signals
- The file is small and focused, with extensive comments explaining recovery invariants.
- There are no explicit tests; correctness is observed through partial parse continuation rather than standalone outputs.
