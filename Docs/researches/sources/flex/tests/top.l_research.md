# Research: sources/flex/tests/top.l

## Purpose
This scanner verifies Flex's `%top{...}` support and header generation. The real assertion is that code from `%top` appears early enough in the generated output to satisfy declarations used inside the regular `%{...%}` prologue and that the generated header exposes the expected reentrant API.

## Important APIs/Data Structures
The key features are `%top{}`, `%option header="top.h"`, `%option reentrant`, and the generated `test*` API family declared in `top.h`. Inside the scanner, the important compile-time datum is `DEFINE_ME`, which must be visible before the prologue checks it.

## Control Flow
The scanner itself is trivial: a single `.|\n` rule consumes all input and performs no action. The real flow is build-time, where Flex must merge `%top` content before the normal prologue and emit a usable header for `top_main.c`.

## Dependencies
It depends on Flex's support for `%top`, header generation, reentrant API emission, `config.h`, and the external companion program `top_main.c`. Runtime input can be any text, supplied by `top.txt`.

## Integration Points
This file integrates with `top_main.c`, which compiles against the generated `top.h`, and with the general wrapper conventions that feed `top.txt` at runtime. It is therefore both a code-generation and a compile-interface test.

## Risks
This test is sensitive to output ordering in generated code and to completeness of declarations in `top.h`. A regression can show up either as preprocessor failure from `DEFINE_ME` being unseen or as missing prototypes/types in the header.

## Test/Build Signals
Successful signals include scanner generation, compilation of `top_main.c` without warnings about missing declarations, and eventual runtime completion with `TEST RETURNING OK.` from the companion program.
