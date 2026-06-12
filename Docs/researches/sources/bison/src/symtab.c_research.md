# Research: sources/bison/src/symtab.c

Purpose
- Implements Bison's symbol-table subsystem, covering symbol and semantic-type interning, declaration tracking, aliases, `%type` and code-property assignment, precedence/associativity bookkeeping, token-number assignment, translation tables, and end-of-parse validation.

Important APIs/Data Structures
- Owns the main `symbol_table` and `semantic_type_table` hash tables plus sorted snapshots `symbols_sorted` and `semantic_types_sorted`.
- Manages distinguished symbols `acceptsymbol`, `errtoken`, `undeftoken`, and `eoftoken`.
- Exposes a broad API for symbol lookup/creation, aliasing, type and class setting, token-code setting, code-property queries, definition checking, packing, precedence registration, associativity usage tracking, and warning emission.
- Uses `sym_content` to hold semantic type names, code props, token codes, precedence, associativity, class, declaration status, and internal numbering.

Control Flow
- `symbols_new` initializes the hash tables and creates built-in symbols, including alias pairs for `YYerror`/`error` and `YYUNDEF`/`$undefined`.
- Lookup calls intern `uniqstr` keys into hash tables and lazily allocate symbol or semantic-type records.
- During grammar reading, setters such as `symbol_type_set`, `symbol_class_set`, `symbol_code_set`, `symbol_precedence_set`, and `symbol_make_alias` accumulate metadata with redeclaration checks.
- `symbols_check_defined` sorts entries by source order and finalizes undefined-symbol diagnostics, default class assignment, and semantic-type usage checks.
- `symbols_pack` assigns final numeric order, removes alias holes, constructs token translation tables, and marks internal aliases translatable when needed.
- Precedence graph helpers record ordering and associativity usage so `print_precedence_warnings` can detect useless declarations.

Dependencies
- Includes `system.h`, `assure.h`, `fstrcmp.h`, `hash.h`, `quote.h`, `complain.h`, `gram.h`, `getargs.h`, and `intprops.h`.
- Depends heavily on `uniqstr` interning and on global grammar counters such as `ntokens`, `nnterms`, `nsyms`, `symbols`, `token_translations`, and `max_code`.

Integration Points
- Serves as the authoritative symbol metadata layer for grammar reading, action scanning, precedence/conflict resolution, parser-table generation, and diagnostics.
- `symbol_code_props_get` bridges per-symbol, per-type, and default `%printer`/`%destructor` resolution.
- Token translation packing feeds the generated parser's `yytranslate` logic.

Risks
- This subsystem mutates many global counters and arrays, so call ordering across reading, checking, packing, and reduction matters.
- Alias merging rewrites ownership of `sym_content`, which is efficient but easy to break if later code assumes one symbol owns one content record.
- Several user-facing diagnostics depend on sorted-by-location snapshots taken late; creating more symbols afterward is explicitly forbidden.

Test/Build Signals
- Build depends on nearly every front-end subsystem, making this a central integration point.
- Regression tests should cover undefined symbols, fuzzy suggestions, alias conflicts, token-code collisions, default code-prop fallback, semantic-type warnings, translation-table packing, and useless precedence diagnostics.
