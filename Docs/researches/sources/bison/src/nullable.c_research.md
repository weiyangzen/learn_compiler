# Research: sources/bison/src/nullable.c

## Purpose
This file computes which nonterminals are nullable, meaning they can derive the empty string. Nullable information is a foundational grammar property reused by lookahead propagation, counterexample generation, and other grammar analyses.

## Important APIs/Data Structures
The main exported global is `bool *nullable`, indexed by `nonterminal_number - ntokens`. Public APIs are `nullable_compute()` and `nullable_free()`. Internally, the algorithm uses `rcount` to track remaining unresolved RHS symbols per rule, `rsets` to map each nonterminal to rules waiting on it, `relts` as storage for linked rule-list nodes, and a symbol queue for breadth-first propagation.

## Control Flow
`nullable_compute` initializes all nonterminals as non-nullable, scans useful rules, and separates them into two cases. Empty RHS rules immediately mark their LHS nullable and enqueue it. Rules whose RHS contains only nonterminals increment a per-rule countdown and register themselves on each RHS symbol's waiting list. The queue then propagates: when a nullable nonterminal is dequeued, every waiting rule decrements its countdown, and rules reaching zero mark their LHS nullable and enqueue it. Optional tracing prints the resulting table.

## Dependencies
The code depends on `gram.h`, `reduce.h`, and `symtab.h`, plus trace options from `getargs.h`. It uses `rules[r].useful` to ignore grammar that has already been reduced away.

## Integration Points
`lalr.c`, `ielr.c`, and `lssi.c` all rely on `nullable` when determining lookahead propagation or applicability through nullable nonterminal tails. `main.c` runs `nullable_compute()` after grammar reduction and frees the table during shutdown.

## Risks
The algorithm intentionally ignores useless rules and assumes reduced grammar state, so changing phase ordering would produce wrong answers. The indexing scheme excludes tokens and depends on `ntokens` remaining stable. Because the implementation uses preallocated linked-node storage sized from `nritems` and `nnterms`, future changes to rule registration logic should be checked against that sizing assumption.

## Test/Build Signals
`local.mk` builds this file into the executable. `trace_sets` printing is the main direct debugging aid. Correct downstream behavior in LALR/IELR lookahead propagation and conflict reporting is a strong indirect signal that nullable computation is sound.
