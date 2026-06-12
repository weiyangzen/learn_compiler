# Research: sources/bison/examples/c/pushcalc/calc.y

## Purpose
This grammar adapts the basic calculator example to Bison's push-parser API. It demonstrates how a client can drive parsing token by token with `yypstate` and `yypush_parse` while keeping the language semantics nearly identical to the pull-parser `calc` example.

## Important APIs/Data Structures
Key interfaces are `%define api.pure full`, `%define api.push-pull push`, `%define api.header.include {"calc.h"}`, `%define api.value.type union`, `%define parse.error detailed`, `%define parse.trace`, token `NUM`, and runtime functions `yylex(YYSTYPE *)`, `yyerror`, `yypstate_new`, `yypush_parse`, and `yypstate_delete`. Semantic values are still `double`-based.

## Control Flow
The grammar rules are nearly the same as the basic calculator, including line-based evaluation and error recovery. The important control-flow difference is in `main`: it scans a token into a local `YYSTYPE`, feeds it to `yypush_parse` inside a loop, continues while the status is `YYPUSH_MORE`, then deletes the parser state and returns the final status.

## Dependencies
It depends on standard C headers and on generated push-parser interfaces from the C skeleton. Because the parser is pure, semantic values are passed explicitly into `yylex` and `yypush_parse` rather than through global variables alone.

## Integration Points
This file integrates with the standalone and Automake pushcalc build rules and conceptually exercises the push-state logic emitted from `sources/bison/data/skeletons/yacc.c`. It is the simplest example in the work item that directly consumes `yypstate` APIs.

## Risks
The main risk is API-specific correctness: clients must respect the push-parser status loop and state lifetime or parsing stops early or leaks state. The grammar also contains a small semantic-action typo risk surface because push and pull versions are so similar that copy/paste mistakes are easy to miss during maintenance.

## Test/Build Signals
Signals include successful use of `yypstate_new`, `yypush_parse`, and `YYPUSH_MORE`, plus the same arithmetic behavior expected from the basic calculator. `-p` support continues to expose parser traces in the push-driven execution path.
