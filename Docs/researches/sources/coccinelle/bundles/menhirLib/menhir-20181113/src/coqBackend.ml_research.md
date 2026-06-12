# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/coqBackend.ml

## Purpose
Generates the Coq back-end output for Menhir. The `Run` functor walks the finalized grammar and LR(1) automaton, emits Coq definitions for symbols, productions, states, parser tables, and optionally proof obligations and parser correctness theorems.

## Important APIs/Data Structures
- `Run(T).write_all : out_channel -> unit` is the public entry point.
- Internal printers such as `print_term`, `print_nterm`, `print_prod`, `print_st`, `print_symbol` convert Menhir IR identifiers into Coq constructor names.
- `prod_ids` memoizes per-nonterminal production numbering via `ProductionMap` and `SymbolMap`.
- Emission helpers include `write_grammar`, `write_automaton`, `write_theorems`, plus focused writers for terminals, nonterminals, productions, actions, gotos, past stack summaries, and LR items.
- `write_optimized_int31` specializes integer emission for Coq `Int31`.

## Control Flow
Module initialization first validates Coq-specific constraints: no `$` keywords in actions, no `error` token, no `%parameter`, and declared OCaml types must already be available unless `coq_no_actions` is set. `write_all` then emits imports, optional user preludes, the grammar module, the automaton module, and theorem section. Table generation depends on `Default`, `Analysis`, `Invariant`, `Lr1`, `Lr0`, and `Front.grammar`; theorem generation additionally emits parser entry definitions and correctness/completeness lemmas.

## Dependencies
Direct dependencies include `Grammar`, `Default`, `Analysis`, `Invariant`, `Front`, `Printer`, `Action`, `Settings`, `Error`, `Lr1`, `Lr0`, `Item`, `Keyword`, `Stretch`, and Menhir utility maps/sets. It also assumes Coq library names from `Settings.coq_lib_path`.

## Integration Points
This module is a back-end stage that consumes the same normalized grammar IR used by other code generators. It depends on `Default` for default reductions, `Invariant` for stack-shape metadata, and `Front.grammar` for preludes and parameter checks. The generated Coq code targets MenhirLib Coq modules such as `Grammar`, `Automaton`, `Alphabet`, and `Main`.

## Risks
The code relies on many global invariants: inferred Coq types are unavailable, pseudo terminals must be filtered, final states are detected via `Default.has_default_reduction`, and several extraction stubs intentionally emit `assert false`. Name generation is string-based, so collisions or normalization surprises would surface in emitted Coq. Some failures still use `assert false` for states considered unreachable.

## Test/Build Signals
The module logs no dedicated tests, but build-time signals are strong: invalid grammar features call `Error.error` during module initialization, and `Time.tick "Computing default reductions"` plus downstream Coq compilation provide integration feedback. Successful use requires the rest of the automaton analysis pipeline to have completed first.
