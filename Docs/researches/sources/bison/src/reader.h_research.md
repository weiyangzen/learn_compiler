# Research: sources/bison/src/reader.h

## Purpose
`reader.h` declares the grammar-reading and rule-construction interface shared between the generated grammar parser and the rest of Bison's front-end. It exposes the mutable front-end state and callbacks that `parse-gram` uses while reading a `.y` file.

## Important APIs/Data Structures
- `typedef struct merger_list` records `%merge` function metadata:
  - linked-list `next`,
  - merge function `name`,
  - representative `symbol *sym` used for result type agreement,
  - `type_declaration_loc`.
- Exported globals:
  - `merge_functions`,
  - `start_symbols`,
  - `union_seen`,
  - `default_prec`.
- Rule-construction APIs:
  - `grammar_start_symbols_add`,
  - `grammar_current_rule_begin`,
  - `grammar_current_rule_end`,
  - `grammar_midrule_action`,
  - `grammar_current_rule_empty_set`,
  - `grammar_current_rule_prec_set`,
  - `grammar_current_rule_dprec_set`,
  - `grammar_current_rule_merge_set`,
  - `grammar_current_rule_expect_sr`,
  - `grammar_current_rule_expect_rr`,
  - `grammar_current_rule_symbol_append`,
  - `grammar_current_rule_action_append`,
  - `grammar_current_rule_predicate_append`.
- Top-level front-end entry point `reader(const char *gram)`.
- `symbol *switching_token(const symbol *start)` exposes synthetic token creation for multistart grammars.

## Control Flow
- The parser generated from `parse-gram.y` calls these functions directly from semantic actions while scanning the grammar file.
- `reader()` is the higher-level entry point that sets up parsing and then converts the collected linked representation into internal grammar tables.
- Consumers can also inspect `union_seen` and `default_prec` to understand declaration-derived front-end state after parsing.

## Dependencies
- Includes `location.h`, `symlist.h`, `named-ref.h`, and `parse-gram.h`.
- Public signatures depend on types such as `symbol`, `symbol_list`, `uniqstr`, `named_ref`, and `location`.

## Integration Points
- This header is the contract between generated parser code and `reader.c`.
- It also links the front-end to later compilation stages by exposing global state that affects parser construction and reporting.
- `parse-gram.h` inclusion means parser token/value/location definitions are available alongside reader APIs for tightly coupled consumers.

## Risks
- The API surface exposes mutable globals and incremental-construction functions rather than a confined object model, so misuse outside the intended parser flow could corrupt grammar state.
- Ordering requirements are implicit: append/setter functions assume an active current rule established by `grammar_current_rule_begin`.
- Because the header includes generated parser definitions, stale generated files can cascade into reader-side build issues.

## Test/Build Signals
- Compile-time success requires consistent type definitions across `parse-gram.h`, `symtab`, and `symlist`.
- Runtime validation comes from full grammar reads via `reader()` and from rule-construction callbacks behaving correctly under parser-driven sequencing.
- Midrule, multistart, and `%merge` scenarios are particularly important integration tests for this interface.
