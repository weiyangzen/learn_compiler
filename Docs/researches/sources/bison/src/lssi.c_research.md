# Research: sources/bison/src/lssi.c

## Purpose
This file implements lookahead-sensitive state-item searches used for counterexample generation. It augments plain state-item traversal with precise or approximated follow-set constraints so reverse and forward searches only explore derivational paths compatible with a requested lookahead.

## Important APIs/Data Structures
The private `lssi` structure stores a state-item number, BFS parent pointer, lookahead bitset, and ownership flag for that bitset. Public APIs are `shortest_path_from_start`, `intersect_symbol`, `intersect`, and `lssi_reverse_production`. Internally, the file uses hash tables to deduplicate `(state-item, lookahead)` search nodes and GL linked lists for BFS queues and result paths.

## Control Flow
`eligible_state_items` performs a reverse reachability search from a target item through `revs` edges to prune later BFS. `shortest_path_from_start` then runs a breadth-first search from state-item 0, preserving lookahead sets across shift transitions and recomputing follow-like lookahead sets when taking production steps. Once a target with the desired next symbol is found, it reconstructs the path via parent pointers. `lssi_reverse_production` walks reverse production edges and filters predecessor items based on whether their local shift/reduce context can admit the requested lookahead.

## Dependencies
The code depends on linked-list containers from gnulib, hashing utilities, `nullable.h`, state-item graph definitions from `lssi.h`/`state-item.h`, and trace flags from `getargs.h`.

## Integration Points
Counterexample generation can use these routines to produce concrete conflict traces that respect lookahead constraints instead of merely structural reachability. The file reads grammar-level concepts such as `FIRSTS`, `nullable`, and symbol classes to keep state-item traversals semantically meaningful.

## Risks
This is algorithmically subtle code with custom ownership of shared lookahead bitsets across queued nodes. The search uses an approximation strategy noted in the header comments, so there is a deliberate memory/precision tradeoff. Any change to state-item graph semantics, `FIRSTS`, or nullable propagation can invalidate the filtering logic in ways that produce wrong or non-minimal counterexample paths rather than obvious crashes.

## Test/Build Signals
`local.mk` compiles this file into the main executable. Useful runtime signals are `trace_cex` output and successful generation of believable shortest conflict paths. Because the functions are used for diagnostics rather than core table generation, regressions may surface as poor or impossible counterexamples instead of parser failures.
