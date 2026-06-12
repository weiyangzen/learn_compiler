# Research: sources/bison/src/tables.h

Purpose
- Declares the public parser-table outputs and the generation/freeing entry points for Bison's LALR/GLR table builder.

Important APIs/Data Structures
- Documents the semantics of the generated parser tables in detail: `YYTRANSLATE`, `YYTNAME`, `YYTOKNUM`, `YYRLINE`, `YYRHS`, `YYPRHS`, `YYR1`, `YYR2`, `YYSTOS`, `YYFINAL`, `YYTABLE`, `YYCHECK`, `YYDEFACT`, `YYDEFGOTO`, `YYPACT`, and `YYPGOTO`.
- Exposes globals `nvectors`, `base`, `base_ninf`, `conflict_table`, `conflict_list`, `conflict_list_cnt`, `table`, `check`, `table_ninf`, `yydefgoto`, `yydefact`, and `high`.
- Declares `tables_generate` and `tables_free`.

Control Flow
- The header frames table generation as a one-shot phase that produces packed arrays later consumed by code emitters and parser skeletons.
- The extensive comments explain how callers should interpret default actions versus indexed `yytable` lookups.

Dependencies
- Includes `state.h` for `state_number` and `rule_number`.
- The exported globals depend on parser-generation phases having already assigned consistent symbol, rule, and state numbering.

Integration Points
- This is the contract between parser table construction and code emission, including both deterministic and GLR-specific conflict side data.

Risks
- The API is almost entirely global-state based, so consumers can observe half-initialized tables if generation order is wrong.
- The semantic meaning of zero, negative infinity, and negative reduce entries is subtle and must stay aligned with skeleton code.

Test/Build Signals
- Build failures usually reflect type mismatches with the automaton or code generator.
- Runtime tests should verify that emitted parsers interpret these tables exactly as described in the header comments.
