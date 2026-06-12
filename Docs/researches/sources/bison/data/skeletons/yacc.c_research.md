# Research: sources/bison/data/skeletons/yacc.c

## Purpose
This is Bison's Yacc-compatible C parser skeleton, written as an m4 template that expands into generated parser implementations. It centralizes how `%define` settings such as pure parsing, push/pull APIs, LAC, locations, and detailed errors affect the emitted C code.

## Important APIs/Data Structures
The file's key interfaces are m4 macros like `b4_pure_if`, `b4_declare_yyparse`, `b4_declare_scanner_communication_variables`, `b4_parse_state_variable_macros`, and the generated parser-side constructs such as `yyparse`, `yypush_parse`, `yypstate`, `yysymbol_kind_t`, and error-context helpers. The large static tables, state variables, and cleanup/error labels are template fragments rather than ordinary hand-written runtime code.

## Control Flow
Expansion starts by selecting defaults for parser features (`api.pure`, `api.push-pull`, `parse.lac`) and then conditionally emits declarations, tables, helper functions, and parser entry points. The tail of the file shows the main generated parse loop and its error-recovery paths: syntax-error reporting, `YYERROR` handling, stack popping, lookahead cleanup, accept/abort/ENOMEM exits, and final stack deallocation.

## Dependencies
It depends on `c.m4` through `m4_include`, on Bison's `%define` value machinery, and on the runtime contracts expected by generated C parsers such as `yylex`, `yyerror`, `YYSTACK_ALLOC`, `YYLLOC_DEFAULT`, and optional LAC helpers. The emitted code also assumes the surrounding Bison build has already computed parse tables and symbol metadata.

## Integration Points
This skeleton is the integration point between Bison's front-end grammar analysis and the generated C parser files used by examples and real consumers. Changes here affect every parser that selects the Yacc/C skeleton, including push-parser examples like `sources/bison/examples/c/pushcalc/calc.y` and error-heavy examples such as `sources/bison/examples/c/bistromathic/parse.y`.

## Risks
Because the file is feature-flag dense and mixes m4 with C fragments, regressions can be subtle: one conditional branch can break only pure parsers, only push parsers, or only parsers with locations and detailed errors. Error-recovery and cleanup paths are especially risky because they must keep semantic values, locations, and stack ownership consistent across many configuration combinations.

## Test/Build Signals
There is no standalone build target in this file; the main signals are the generated parser entry points and the explicit support for debug traces, LAC, custom/detailed/simple error modes, and push-state cleanup. Any consumer that regenerates C parsers through this skeleton is effectively exercising it.
