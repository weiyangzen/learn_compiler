# Research: sources/bison/src/reader.c

## Purpose
`reader.c` is the central front-end that converts a parsed Bison grammar into Bison's internal grammar IR. It accumulates symbol-list representations of rules while `parse-gram` runs, validates rule-level semantics, creates synthetic start rules, resolves merge-function metadata, translates actions, and finally packs the result into `rules[]` and `ritem`.

## Important APIs/Data Structures
- Public APIs used by the parser actions:
  - `grammar_start_symbols_add`,
  - `grammar_current_rule_begin`,
  - `grammar_current_rule_end`,
  - `grammar_midrule_action`,
  - directive setters such as `grammar_current_rule_prec_set`, `_empty_set`, `_dprec_set`, `_merge_set`, `_expect_sr`, `_expect_rr`,
  - appenders `grammar_current_rule_symbol_append`, `_action_append`, `_predicate_append`,
  - top-level `reader(const char *gram)`,
  - `switching_token(const symbol *start)`,
  - `free_merger_functions`.
- Core file state:
  - `grammar` / `grammar_end` store the temporary linked representation of all rules,
  - `current_rule` and `previous_rule_end` track the active rule,
  - `start_symbols`, `merge_functions`, `union_seen`, `default_prec` are global front-end state.
- `merger_list` records `%merge` functions and the symbol type they must agree on.

## Control Flow
- `reader()` initializes symbols, opens the grammar scanner, runs `gram_parse()`, closes the scanner, sets default `%define` front-end variables, and if no hard complaints occurred runs `check_and_convert_grammar()`.
- While parsing:
  - declarations/rules append into a linked `symbol_list` grammar encoding,
  - actions may be converted into midrule productions by `grammar_midrule_action()`,
  - symbol usage/status and per-rule metadata are tracked incrementally.
- `check_and_convert_grammar()` performs the main normalization pipeline:
  1. ensure there is at least one rule,
  2. synthesize `YYEOF`/`$end` if needed,
  3. create one or multiple synthetic start rules,
  4. check undefined symbols and pack symbol numbers,
  5. validate start symbols,
  6. translate all code props so `used` flags and type checks are ready,
  7. call `packgram()` to populate `rules[]` and `ritem`,
  8. free the temporary linked grammar.
- `packgram()` is the final lowering step. It iterates linked rules, validates them via `grammar_rule_check_and_complete()`, propagates precedence/merge/action data, writes rhs symbol numbers into `ritem`, and builds each `rule` record.

## Dependencies
- Depends broadly on front-end and IR subsystems: `complain.h`, `conflicts.h`, `files.h`, `fixits.h`, `getargs.h`, `gram.h`, `muscle-tab.h`, `symlist.h`, `symtab.h`, `scan-gram.h`, `scan-code.h`.
- Uses formatting/memory helpers from `quote.h`, `vasnprintf.h`, and `system.h`.
- Code translation relies on `code_props_*` APIs and action scanner state.

## Integration Points
- `parse-gram.y` semantic actions use this file as their construction backend.
- The resulting `rules[]`, `ritem`, symbol numbers, and start rules feed the entire downstream parser-construction pipeline.
- Diagnostics and fix-it suggestions emitted here surface directly to users for grammar authoring errors and warnings.
- `%define` front-end defaults and checks here influence later table construction/report behavior, especially LR mode and default-reduction policy.

## Risks
- This file is stateful and highly order-dependent; parser actions can leave partially constructed rules whose invariants are only repaired later.
- Midrule action lowering is one of the trickiest parts: it mutates rule numbering, splices linked lists, and transfers conflict/action metadata.
- Rule validation mixes semantics, diagnostics, fixits, and language-specific behavior (notably C++ default actions), making regressions easy if refactored carelessly.
- Start-rule synthesis for multistart grammars introduces synthetic switching tokens and delayed action creation, which affects numbering and type handling.

## Test/Build Signals
- Strong signals include successful parsing plus correct population of `rules[]`, `ritem`, symbol numbers, and start rules for single-start and multi-start grammars.
- Regression tests should cover `%empty`, `%prec`, `%dprec`, `%merge`, `%expect[-rr]`, midrule actions, typed symbols, duplicate/deprecated directives, and undefined/start-symbol errors.
- `trace_sets` output from `packgram()` and user-visible `.output`/XML reports indirectly validate that lowering produced the expected internal grammar.
