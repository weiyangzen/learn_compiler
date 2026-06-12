# Research: sources/bison/src/gram.h

## Purpose
This header defines Bison's core in-memory grammar model. It explains how tokens, nonterminals, rules, and packed RHS items are encoded, and it exposes the global arrays and helper functions that nearly every parser-construction phase consumes.

## Important APIs/Data Structures
The key scalar globals are `nsyms`, `ntokens`, `nnterms`, `nrules`, and `nritems`. `item_number` encodes either a symbol number or a negated rule number, with inline helpers to convert and classify values. `rule` stores source/display numbering, LHS and RHS pointers, precedence metadata, locations, usefulness, GLR-specific data, conflict expectations, and user action text. `symbols`, `rules`, `ritem`, `token_translations`, `max_code`, and `required_version` are exported globals. Inline helpers such as `item_rule`, `rule_is_initial`, and the symbol/rule conversion helpers define the low-level contract the automaton code relies on.

## Control Flow
The header itself contains no dynamic control flow, but its inline routines encode the standard navigation path through the grammar: move through `ritem` until a negative entry, map that sentinel back to a `rule`, and interpret nonnegative values as symbol numbers. The file also partitions exported utilities into printing, reporting, and cleanup responsibilities.

## Dependencies
It depends on `system.h`, `location.h`, and `symtab.h`. Those bring in base types, source-location handling, and symbol-table content definitions used inside `rule`.

## Integration Points
`lr0.c`, `lalr.c`, `ielr.c`, `nullable.c`, `output.c`, and reporting code all build directly on these types and globals. The inline encodings are especially important because parser-state construction, lookahead propagation, and output generation all index through the same packed arrays.

## Risks
This header exposes a large mutable global state surface. The `item_number` dual encoding is efficient but brittle: any code that forgets whether a value is a symbol or a rule number can silently mis-index. The difference between source rule numbering, display numbering, and useful-rule numbering is subtle and is a likely source of maintenance bugs.

## Test/Build Signals
`local.mk` lists `src/gram.h` as a shipped source header. The clearest validation is end-to-end parser generation, because nearly every algorithm in this subset depends on the exact layout described here. Assertions in consumers such as `gram.c`, `lr0.c`, and `lalr.c` provide some runtime structural checks.
