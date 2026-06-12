# Research: sources/cmake/Source/LexerParser/cmFortranParser.cxx

## Purpose
This file is the generated Bison implementation for CMake's Fortran dependency parser. It turns the grammar from `cmFortranParser.y` into an executable reentrant parser and dispatches recognized constructs such as `use`, `module`, `submodule`, `include`, and preprocessor conditionals into the `cmFortranParser` callback surface.

## Important APIs/Data Structures
- `int cmFortran_yyparse(yyscan_t yyscanner)`: main parser entry point.
- `static void cmFortran_yyerror(yyscan_t yyscanner, const char* message)`: forwards syntax errors to `cmFortranParser_Error`.
- `YYSTYPE`: generated semantic value union containing `char* string`; string-bearing tokens are heap managed.
- `enum yysymbol_kind_t`: generated token/nonterminal inventory used by the parser state machine.
- `yydestruct(...)`: generated cleanup hook that frees `STRING`, `WORD`, and `CPP_INCLUDE_ANGLE` payloads on error or discard.

## Control Flow
- Parser setup comes from the Bison skeleton, but the important behavior is in the reduction actions compiled from `cmFortranParser.y`.
- `yyparse` repeatedly pulls tokens from the paired lexer through `yylex`, shifts/reduces them, and invokes parser callbacks when grammar productions match.
- Reductions for `USE`, `MODULE`, `SUBMODULE`, `INCLUDE`, line directives, and preprocessor directives call the corresponding `cmFortranParser_Rule*` helpers immediately, then free consumed strings.
- `INTERFACE` and `END INTERFACE` productions toggle parser state through `cmFortranParser_SetInInterface`.
- Error recovery uses the `error EOSTMT` rule, so unrecognized statements are skipped until end-of-statement instead of aborting the parse outright.

## Dependencies
- Includes `cmFortranParser.h`, which defines the parser object interface and callback hooks.
- Depends on the scanner contract via `YY_DECL`, `yyscan_t`, and `cmFortran_yyget_extra`.
- Includes `cmFortranParserTokens.h` for the generated token definitions and `cmsys/String.h` for case-insensitive handling of `intrinsic`/`non_intrinsic`.
- Uses C runtime allocation helpers through `free`, with warning suppressions around generated code for MSVC, GCC, and Clang.

## Integration Points
- The scanner passes the owning `cmFortranParser*` in the reentrant lexer's extra data; every semantic action retrieves it with `cmFortran_yyget_extra`.
- This file is the concrete implementation behind the generated declaration in `cmFortranParserTokens.h`.
- It is tightly coupled to `cmFortranParser.y`: regenerating the parser will rewrite nearly all of the logic here except the user prologue content embedded at the top.

## Risks
- Because it is generated output, manual edits are fragile and will be lost when Bison regenerates the file.
- Memory ownership depends on every action and destructor freeing exactly the right string tokens; mismatches would leak or double free on parse errors.
- The parser is intentionally permissive via `error EOSTMT`, which helps dependency scanning survive malformed code but can hide grammar drift or missed constructs.
- Behavior depends on lexer tokenization matching the grammar precisely; token changes in the scanner or grammar can silently alter dependency discovery.

## Test/Build Signals
- The file header documents the build recipe: `bison --name-prefix=cmFortran_yy --defines=cmFortranParserTokens.h -ocmFortranParser.cxx cmFortranParser.y`.
- It identifies the generator version as GNU Bison 3.8.2, which matters for reproducibility of generated code.
- There are no inline tests here; the strongest local signal is successful regeneration/compilation together with the paired lexer and parser interface.
