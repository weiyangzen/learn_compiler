# Research: sources/bison/src/ielr.c

## Purpose
This file implements the post-LR(0) automaton refinement pipeline for Bison's LR family modes. It handles plain LALR setup, canonical LR splitting, and full IELR state splitting, with IELR-specific auxiliary relation construction, inadequacy annotation analysis, and final recomputation of reduction lookaheads.

## Important APIs/Data Structures
The public entry point is `ielr()`, with `ielr_item_has_lookahead()` exported for annotation logic. Internally, the file defines `LrType` for `%define lr.type`, several bitset/relation builders, predecessor tables, and a private `state_list` wrapper that augments each `state` with recomputation flags, optional per-item lookahead sets, and circular isocore linkage. Key derived tables are `follow_kernel_items`, `always_follows`, predecessor arrays, inadequacy lists, and annotation lists.

## Control Flow
`ielr()` first dispatches on `lr.type`: LR(0) only builds goto maps, LALR runs `lalr()`, canonical LR and IELR proceed into four timed phases. Phase 1 computes auxiliary tables from `ritem`, gotos, nullable symbols, and predecessor relations. Phase 2 computes inadequacy/annotation lists unless canonical LR is requested. Phase 3 walks states as isocores, recomputes successor lookaheads, merges compatible states, or clones new isocores when compatibility fails. Phase 4 rebuilds reduction lookaheads either by copying canonical LR item lookaheads into reductions or by rerunning `lalr()` after state splitting.

## Dependencies
The implementation depends on `lalr.h`, `nullable.h`, `relation.h`, `state.h`, `symtab.h`, `%define` access via `muscle-tab.h`, and IELR support types in `AnnotationList.h`. It also uses `timevar.h` heavily for phase accounting.

## Integration Points
`main.c` invokes `ielr()` after LR(0) state generation and before conflict solving. The file consumes LALR goto/follow infrastructure, mutates the global `states` array and `nstates`, and coordinates with `AnnotationList__compute_from_inadequacies` plus inadequacy cleanup. Its final state numbering and lookahead sets feed conflict analysis and table generation.

## Risks
This is the densest algorithmic file in the subset. It mixes global mutable automaton state, recursive lookahead propagation, compatibility heuristics based on dominant contributions, and state cloning. The comments explicitly note a known approximation risk when splitting successors after partial propagation, where stale extra lookaheads can temporarily remain in merged states until phase 4 recomputation. Maintenance risk is high because correctness depends on subtle invariants about sorted kernel items, goto mapping, and annotation semantics.

## Test/Build Signals
`local.mk` compiles `src/ielr.c` and `src/ielr.h` plus annotation/inadequacy support files into the executable. Runtime trace flags such as `trace_ielr` and timing buckets (`tv_ielr_phase1` through `tv_ielr_phase4`) are built-in verification aids. End-to-end signals are successful generation for grammars that require IELR or canonical LR precision and stable conflict counts after splitting.
