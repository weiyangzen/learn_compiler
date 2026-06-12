# Research: sources/bison/src/reduce.h

Purpose
- Declares the public interface for Bison grammar reduction and exposes the post-reduction metadata that other modules need after dead grammar elimination.

Important APIs/Data Structures
- Declares `reduce_grammar`, `reduce_output`, `reduce_token_unused_in_grammar`, `reduce_nonterminal_useless_in_grammar`, and `reduce_free`.
- Exposes `nterm_map` as the old-to-new nonterminal numbering map created by `reduce_grammar`.
- Exposes `nuseless_nonterminals` and `nuseless_productions` as summary counts.

Control Flow
- The intended call sequence is `reduce_grammar` first, optional queries and `reduce_output` afterward, then `reduce_free` during teardown.
- The contract comment on `reduce_nonterminal_useless_in_grammar` explicitly requires `reduce_grammar` to have run first.

Dependencies
- Depends on `FILE`, `bool`, `symbol_number`, and `sym_content` types supplied transitively by the including compilation unit.
- Couples directly to the grammar numbering model by exposing `nterm_map` and useless-count globals.

Integration Points
- Used by later reporting, symbol filtering, and any pass that must translate old nonterminal indices to reduced indices.
- Serves as the narrow API boundary around the more invasive global-state rewriting done in `reduce.c`.

Risks
- Consumers can misuse `nterm_map` or the useless-query helpers before initialization because the API is stateful rather than object-based.
- The header exposes mutable globals, so downstream code can accidentally corrupt reduction metadata.

Test/Build Signals
- Build-time breakage would usually come from mismatched type visibility or changed grammar core typedefs.
- Runtime validation depends on clients respecting the documented ordering around `reduce_grammar` and `reduce_free`.
