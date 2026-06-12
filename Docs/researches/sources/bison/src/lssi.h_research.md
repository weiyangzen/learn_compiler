# Research: sources/bison/src/lssi.h

## Purpose
This header declares the lookahead-sensitive state-item search utilities used by Bison's counterexample machinery. It documents the intent of each helper and the approximation around `follow_L` handling.

## Important APIs/Data Structures
The main APIs are `shortest_path_from_start`, `intersect_symbol`, `intersect`, and `lssi_reverse_production`. The header depends on `state-item.h` for `state_item`, `state_item_number`, and `state_item_list`.

## Control Flow
There is no implementation logic here, but the comments capture the high-level traversal semantics: find shortest state-item paths constrained by lookahead, test whether terminals intersect a symbol set or a nonterminal's FIRST set, and compute reverse production paths compatible with lookahead.

## Dependencies
The only direct include is `state-item.h`. The semantics described in comments also assume access to FIRST and nullable information supplied elsewhere.

## Integration Points
Counterexample and diagnostic code can include this header to query paths through the state-item graph without embedding LSSI logic. The reverse-production helper is especially tailored to reduction/backtracking style analyses.

## Risks
The comments note that the implementation intentionally ignores some precise `follow_L` information to save memory, so the API contract is approximate by design. Consumers must treat these helpers as diagnostic aids rather than parser-correctness primitives.

## Test/Build Signals
`local.mk` lists the header and implementation together. Validation comes from counterexample workflows that need shortest paths and lookahead-sensitive predecessor filtering.
