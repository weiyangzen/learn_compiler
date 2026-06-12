# Research: sources/bison/src/tables.c

Purpose
- Builds and packs the parser action/goto tables used by generated Bison parsers, including default reductions, default gotos, GLR conflict metadata, vector ordering, sparse packing, and negative-infinity remapping.

Important APIs/Data Structures
- Owns parser table outputs `base`, `table`, `check`, `yydefgoto`, `yydefact`, `conflict_table`, and `conflict_list`.
- Uses intermediate sparse-vector structures `froms`, `tos`, `conflict_tos`, `tally`, `width`, `order`, and the `pos_set` bitset.
- Exposes `tables_generate` and `tables_free`, along with globals such as `nvectors`, `base_ninf`, `table_ninf`, `conflict_list_cnt`, and `high`.

Control Flow
- `tables_generate` allocates vector storage, computes token actions with `token_actions`, computes goto actions with `goto_actions`, sorts non-empty vectors with `sort_actions`, then packs them into `yytable`/`yycheck` via `pack_table`.
- `action_row` resolves per-state token actions by layering reductions, then shifts, then explicit `%nonassoc` errors, selecting a default reduction where allowed and recording unresolved GLR conflicts in `conflrow`.
- `conflict_row` materializes alternative reduction lists for conflicted tokens into `conflict_list`.
- `save_row` and `save_column` convert dense action/goto decisions into sparse vectors.
- `pack_vector` searches for a `base` offset where all entries fit in unused `table` slots; `matching_state` reuses identical action vectors across compatible states.
- `table_ninf_remap` shrinks sentinel ranges so generated tables are more likely to fit in smaller integer types.

Dependencies
- Includes `bitset`, `bitsetv`, `complain.h`, `conflicts.h`, `files.h`, `getargs.h`, `gram.h`, `lalr.h`, `muscle-tab.h`, `reader.h`, `symtab.h`, and `tables.h`.
- Depends on automaton globals such as `states`, `nstates`, `goto_map`, `from_state`, `to_state`, and rule lookahead data.

Integration Points
- Feeds the final parser generator backend with the canonical `yydefact`, `yydefgoto`, `yypact`/`yypgoto`-style base vectors, `yytable`, `yycheck`, and GLR conflict side tables.
- Observes `%define lr.default-reduction` and `nondeterministic_parser`, so it sits directly at the boundary between grammar semantics and generated parser layout.

Risks
- Table packing is sensitive to indexing invariants and sentinel values; subtle mistakes can produce valid-looking but incorrect parser tables.
- The packing heuristic grows `table_size` dynamically and may have performance cliffs on large grammars.
- `matching_state` only reuses vectors when GLR conflict metadata is absent, so feature interactions can change table shape unexpectedly.

Test/Build Signals
- Build depends on the completed automaton, conflict analysis, and grammar numbering pipeline.
- High-value tests include deterministic parser-table golden tests, GLR conflict-list generation, `%nonassoc` explicit errors, default-reduction policy changes, and large grammars that trigger table growth.
