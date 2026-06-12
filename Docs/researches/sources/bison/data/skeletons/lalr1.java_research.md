# Research: sources/bison/data/skeletons/lalr1.java

## Purpose
`lalr1.java` is Bison's Java LALR(1) parser skeleton. It emits the full Java parser class, scanner interface, push/pull parsing variants, stack runtime, optional location tracking, verbose/custom syntax error reporting, debug tracing, and optional LAC simulation for expected-token computation.

## Important APIs/Data Structures
- It begins by including `java.m4`, then layers Java-runtime-specific code generation on top.
- Configuration macros such as `b4_define_state`, `b4_both_if`, `b4_push_if`, and `b4_lac_flag` steer push/pull parser emission and state-variable placement.
- Emitted runtime types include `Lexer`, `SymbolKind`, optional `Location`, `YYStack`, and `Context`.
- Parser entry points include constructors, `parse()`, `push_parse(...)`, `push_parse_initialize()`, `yyaction(...)`, `yyreportSyntaxError(...)`, and LAC helpers.
- State and table helpers include `yyLRGotoState`, `yyPactValueIsDefault`, `yyTableValueIsError`, `yytranslate_`, and generated arrays such as `yypact_`, `yydefact_`, `yytable_`, `yycheck_`, `yyr1_`, and `yyr2_`.

## Control Flow
- The skeleton validates unsupported concepts first, notably rejecting `%header`/`%defines` and `%destructor`.
- It configures push/pull mode from `api.push-pull`, then starts emitting the Java parser source file.
- For pull parsing, `parse()` allocates local parser state; for push parsing, equivalent state is stored as instance fields and initialized with `push_parse_initialize()`.
- The main parse loop is encoded as a `for (;;)` plus a `switch (label)` state machine with labels such as `YYNEWSTATE`, `YYDEFAULT`, `YYREDUCE`, `YYERRLAB`, `YYERRLAB1`, `YYACCEPT`, `YYABORT`, and optional `YYGETTOKEN`.
- `YYStack` provides dynamic arrays for states, values, and optional locations. `yyaction()` executes user reductions, computes default semantic values/locations, and pushes the goto state.
- Error recovery mirrors the C/C++ deterministic skeleton: report once, optionally discard lookahead, pop until the error token can shift, then continue.
- Optional LAC support adds `yylacCheck`, `yylacEstablish`, and `yylacDiscard` to simulate parser progress without consuming input and improve expected-token lists.

## Dependencies
- Depends directly on `java.m4` for declarations, type defaults, parser-table emitters, semantic value casts, and constructor parameter plumbing.
- Uses Java standard library classes including `MessageFormat` and `ArrayList`, plus `java.util.Arrays` indirectly for stack cleanup.
- Consumes grammar-specific tables, token/symbol metadata, semantic actions, translations, and `%code` blocks.
- Assumes Java object-based semantic values, with casts shaped by `api.value.type`.

## Integration Points
- The emitted `Lexer` interface is the boundary between generated parser and user scanner implementation.
- User code plugs in through `%code` blocks, parser constructors, semantic action switch cases, and optional custom `reportSyntaxError`.
- Push parsing and pull parsing share most runtime logic but differ in lifecycle and state ownership, so this skeleton is also the integration point for Bison's Java push-parser API.
- `Context` is the user-facing diagnostic object for detailed/custom syntax errors and expected-token queries.

## Risks
- Push and pull modes share one template but use different state-lifetime models; changes can fix one mode while breaking the other.
- Java semantic values default to `Object`, so type mismatches surface as runtime cast failures rather than compile-time errors unless users provide stricter `api.value.type`.
- The label-driven switch loop is easy to perturb during refactors, especially around token consumption and error recovery.
- LAC logic duplicates parser-table reasoning and therefore risks divergence from the real parse loop if table semantics or label flow change.

## Test/Build Signals
- Strong coverage should include pull-only, push-only, and `both` generation modes, with and without locations and LAC.
- Error-reporting modes (`simple`, `detailed`, `verbose`, `custom`) emit different APIs and message construction paths.
- Rejection paths matter too: `%destructor` and `%header/%defines` should fail early for Java grammars.
- Generated Java compilation is an essential signal because this file emits both declarations and executable runtime code, not just data tables.
