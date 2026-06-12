# Research: sources/bison/src/print.c

## Purpose
`print.c` generates Bison's traditional verbose text report describing the grammar, terminals, nonterminals, parser states, transitions, reductions, conflicts, and optionally counterexamples. It is the human-readable reporting path used for `.output`-style files.

## Important APIs/Data Structures
- `void print_results(void)` is the public entry point.
- Internal helpers break the report into sections:
  - state/item rendering: `print_core`, `print_state`,
  - action rendering: `print_transitions`, `print_errs`, `print_reductions`, `print_actions`,
  - symbol inventories: `print_terminal_symbols`, `print_nonterminal_symbols`.
- `no_reduce_set` is a `bitset` used to suppress reductions hidden by shifts/errors and to detect default-reduction cases.
- The report consumes global automaton/grammar structures: `states`, `rules`, `symbols`, `token_translations`, `yydefact`, and conflict metadata on each state.

## Control Flow
- `print_results()` opens `spec_verbose_file`, emits global grammar/conflict summaries (`reduce_output`, `grammar_rules_partial_print`, `conflicts_output`, `grammar_rules_print`), prints terminal/nonterminal sections, allocates `no_reduce_set`, iterates through all states, and closes the file.
- For each state:
  - `print_core()` prints kernel items or full closures depending on `report_itemsets`,
  - `print_actions()` prints shifts, explicit `%nonassoc` errors, reductions, then gotos,
  - optional solved-conflict text and counterexample reports are appended if enabled.
- `print_reductions()` computes which lookaheads are already consumed by shifts/errors, emits enabled and masked reductions, and verifies default-reduction expectations against `%define lr.default-reduction`.

## Dependencies
- Pulls from many analysis layers: `closure.h`, `conflicts.h`, `counterexample.h`, `gram.h`, `lalr.h`, `lr0.h`, `reduce.h`, `state.h`, `symtab.h`, `tables.h`.
- Uses output/config globals from `files.h`, `getargs.h`, `muscle-tab.h`, and `reader.h`.
- Requires `bitset.h` and `mbswidth.h` for action filtering and aligned multibyte formatting.

## Integration Points
- This is the canonical textual report used by users and tests to inspect parser construction results.
- Shares underlying grammar/automaton data with XML and Graphviz output, so divergences between report modes usually point to mode-specific bugs rather than analysis differences.
- Counterexample integration connects the reporting layer to conflict explanation machinery.

## Risks
- The report is user-visible and often regression-tested textually, so even formatting changes can be compatibility-sensitive.
- Width calculations depend on `mbswidth`, which matters for multibyte symbol names and aligned output.
- The logic for enabled/disabled/default reductions is subtle and must stay aligned with parser table semantics and `lr.default-reduction` settings.
- Because this file reads many global structures, partial or failed analysis earlier in the pipeline can cascade into misleading output if not blocked first.

## Test/Build Signals
- Successful generation of `spec_verbose_file` with state listings for all `nstates` is the primary signal.
- Golden-file regression tests for `.output` reports are likely to be sensitive and valuable here.
- Feature coverage should include itemset display, lookahead display, solved conflicts, counterexamples, useless rules, and different default-reduction modes.
