# Research: sources/bison/src/lalr.h

## Purpose
This header exposes the LALR lookahead-construction API and the goto-indexing tables shared across parser-construction phases. It documents which global arrays are populated and how they group nonterminal transitions.

## Important APIs/Data Structures
The main APIs are `lalr`, `initialize_LA`, `set_goto_map`, `lalr_update_state_numbers`, `lalr_free`, and `map_goto`. The main shared types are `goto_number`, `goto_map`, `from_state`, `to_state`, `ngotos`, and `goto_follows`.

## Control Flow
The header contains no executable logic, but the comments describe the intended phase ordering: `lalr()` normally drives full lookahead construction, `set_goto_map()` can be called alone when only goto indexing is needed, and `lalr_free()` releases lookahead-state after table generation.

## Dependencies
It depends on `bitset.h`, `bitsetv.h`, `gram.h`, and `state.h`. That keeps the header closely tied to grammar and automaton representations.

## Integration Points
`lr0.c` and `ielr.c` include this header to reuse goto indexing and lookahead infrastructure. `main.c` calls `lalr_update_state_numbers` after unreachable-state removal so downstream conflict and table arrays stay aligned.

## Risks
The exported globals are mutable and phase-sensitive. Callers that read them before initialization or after `lalr_free()` will see invalid state. The nonterminal-grouped indexing contract around `goto_map` is subtle and must match transition ordering assumptions elsewhere.

## Test/Build Signals
`local.mk` includes the header in the shipped source set. Runtime validation comes from consistent state renumbering after pruning and from successful conflict/table construction using the populated lookahead sets and goto maps.
