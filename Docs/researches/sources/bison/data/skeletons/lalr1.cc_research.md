# Research: sources/bison/data/skeletons/lalr1.cc

## Purpose
`lalr1.cc` is Bison's primary C++ LALR(1) skeleton. It emits a deterministic parser class, optional header/implementation split, stack/value/location support, debug tracing, lookahead correction (LAC), syntax-error reporting variants, and the canonical shift/reduce parse loop for generated C++ parsers.

## Important APIs/Data Structures
- Generator macros: `b4_shared_declarations`, `b4_yylex`, `b4_symbol_action`, `b4_rhs_value`, `b4_integral_parser_table_declare`, `b4_integral_parser_table_define`.
- Included helper skeletons: `stack.hh` for `stack<T>`, optional `location.cc` for `position`/`location`, and optional `variant.hh` for `value_type`.
- Emitted parser internals include `by_state`, `stack_symbol_type`, `stack_type`, `yystack_`, and optional `context` plus LAC support members.
- Runtime entry points include constructor/destructor, `operator()`, `parse()`, `error(...)`, `yy_destroy_`, debug printers, and syntax-error helpers.
- Table-driven helpers include `yy_lr_goto_state_`, `yy_pact_value_is_default_`, `yy_table_value_is_error_`, `yytranslate_`, and generated arrays such as `yypact_`, `yytable_`, `yycheck_`, `yyr1_`, and `yyr2_`.

## Control Flow
- The skeleton first installs configuration macros, includes helper skeletons, and defines the shared parser declaration block.
- It may emit a separate header file, then emits the implementation file containing constructors, helper methods, parser tables, and the parse loop.
- `parse()` initializes error state, the lookahead symbol, and the stack with the start state.
- The main loop alternates between `yynewstate`, `yybackup`, `yydefault`, and `yyreduce` labels. It reads lookahead via `b4_yylex`, consults parser tables, performs shifts, or enters reductions.
- `yyreduce` constructs `yylhs`, computes default semantic value/location, executes user actions in a switch, then pops RHS symbols and pushes the resulting nonterminal state.
- Errors go through `yyerrlab`, `yyerrorlab`, and `yyerrlab1`, which report diagnostics, discard lookahead, pop states until the error token is shiftable, and resume parsing.
- Optional LAC support adds `yy_lac_check_`, `yy_lac_establish_`, and `yy_lac_discard_` to simulate future shifts and improve expected-token reporting.

## Dependencies
- Includes `c++.m4` and shares the broader C++ skeleton macro ecosystem.
- Depends on generated grammar tables and user code blocks (`%code`, semantic actions, `%printer`, `%destructor`).
- Integrates with optional helpers from `location.cc`, `stack.hh`, and `variant.hh`.
- Uses standard C++ library facilities such as `<vector>`, `<string>`, `<stdexcept>`, `<iostream>`, and optional `libintl.h` for translations.

## Integration Points
- The generated parser class is the public C++ API used by consumers, scanners, and user error hooks.
- `b4_yylex` adapts scanner signatures depending on token constructors, value passing, locations, and `%lex-param`.
- `yy_destroy_` and `yy_print_` are where user `%destructor` and `%printer` code gets injected.
- `context` and `yysyntax_error_` expose richer parse-error information to custom/detailed error handlers.
- This skeleton is the consumer of `stack.hh` and `variant.hh`, so changes there surface directly in generated parser storage and symbol movement.

## Risks
- The file mixes m4-time code generation with a nontrivial C++ runtime, so small macro changes can alter ABI, semantic lifetimes, or generated control flow.
- Variant and non-variant code paths differ significantly, especially around default actions and symbol movement; regressions often only appear in one mode.
- LAC adds a second simulated stack discipline and expected-token logic, which increases maintenance risk and can drift from the real parser if table assumptions change.
- Error recovery and exception handling are label-heavy and stateful; edits can easily introduce double-destruction or skipped cleanup.

## Test/Build Signals
- Strong signals come from compiling generated parsers with combinations of: locations on/off, variants on/off, debug on/off, token constructors on/off, and `parse.lac` set to `none` or `full`.
- `parse.error` modes (`simple`, `verbose`, `custom`, `detailed`) have separate generated helpers and should be exercised independently.
- Header-splitting (`%header`) and no-header paths both matter because `b4_shared_declarations` is emitted into different targets depending on configuration.
