# Research: sources/bison/src/graphviz.c

## Purpose
This file emits Graphviz DOT for Bison-generated state machines. It handles graph prologue/epilogue formatting, node and edge escaping, and a specialized reduction rendering that models reductions as diamond nodes annotated by rule number or acceptance.

## Important APIs/Data Structures
Public entry points are `start_graph`, `output_node`, `output_edge`, `output_red`, and `finish_graph`. Internally, `quote` formats the graph name from `grammar_file`, `no_reduce_bitset_init` derives tokens that suppress reductions in a state, `print_token` appends escaped lookahead names into an obstack, and `conclude_red` emits the actual DOT edges and synthetic reduction nodes.

## Control Flow
`start_graph` writes metadata comments and DOT defaults. `output_edge` performs minimal per-character escaping for labels. `output_red` is the main algorithm: it computes a `no_reduce_set` from shifts and explicit error tokens, determines the default reduction from `yydefact`, then for each reduction partitions lookaheads into enabled and disabled sets. Each partition is serialized through an obstack and finalized by `conclude_red`, which emits a state-to-diamond edge plus the diamond node itself.

## Dependencies
The file depends on quoting support and Bison globals from `files.h`, `gram.h`, `graphviz.h`, and `tables.h`. It also uses `bitset` APIs and obstack helpers supplied through the broader system headers.

## Integration Points
`print_graph`-style reporting code can call this module to produce DOT output from the parser states and generated action tables. It relies on `state`, `reductions`, grammar rule metadata, and parse tables such as `yydefact`, so it sits after table generation and conflict resolution.

## Risks
Reduction rendering is coupled to parser-table semantics, especially default reductions and the notion of hidden reductions when a shift or error token is present. Any future table encoding change must keep this visualization logic aligned. Label escaping is manual and intentionally narrow, so new label sources should be audited for DOT safety.

## Test/Build Signals
`local.mk` builds this file into `src/bison`. Practical validation comes from successful `--graph` output and readable DOT graphs, especially on grammars with conflicts, disabled reductions, and accepting states.
