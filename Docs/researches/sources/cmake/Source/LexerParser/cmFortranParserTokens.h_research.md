# Research: sources/cmake/Source/LexerParser/cmFortranParserTokens.h

## Purpose
This file is the generated Bison interface header for the Fortran parser. It publishes the token numbers, semantic value type, debug hooks, and `cmFortran_yyparse` declaration needed by the lexer/parser integration layer.

## Important APIs/Data Structures
- `enum yytokentype`: exported token IDs for statement terminators, punctuation, Fortran keywords, and preprocessor directives.
- `typedef union YYSTYPE`: semantic value type carrying `char* string`.
- `int cmFortran_yyparse(yyscan_t yyscanner)`: public parser entry point declaration.
- `YYDEBUG` / `cmFortran_yydebug`: optional parser trace support when debugging is enabled.

## Control Flow
- This header does not execute control flow itself; it defines the ABI contract that the scanner and generated parser implementation share.
- The lexer emits one of the exported token kinds and fills `YYSTYPE` for string-bearing tokens.
- The parser implementation in `cmFortranParser.cxx` consumes the same token numbers and semantic layout during parse reductions and error cleanup.

## Dependencies
- Assumes `yyscan_t` is already known at inclusion time, typically through parser/lexer interface headers.
- Its contents are generated from `cmFortranParser.y`, so the grammar is the real source of truth.
- Semantic payload layout depends on the `%union` declaration in the grammar.

## Integration Points
- Any lexer producing tokens for the Fortran parser must include or otherwise match this header's token values and `YYSTYPE`.
- `cmFortranParser.cxx` includes this file to compile the generated parser against the same token definitions it exposes publicly.
- Higher-level code that invokes `cmFortran_yyparse` depends on this declaration and on the scanner object type being consistent.

## Risks
- Manual edits are generator-hostile and will be overwritten the next time Bison runs.
- Token renumbering or payload shape changes can break the lexer/parser boundary if generated files are updated inconsistently.
- The header exposes only `char* string` in `YYSTYPE`; if the grammar later needs richer semantic values, all consumers must be regenerated and recompiled together.

## Test/Build Signals
- The banner identifies GNU Bison 3.8.2 as the generator version.
- Successful compilation of the lexer/parser pair is the main build signal because this header is a shared contract file.
- There are no direct tests here; mismatches generally surface as compile failures or malformed parse behavior.
