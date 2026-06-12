# Research: sources/cmake/Source/LexerParser/cmExprLexer.in.l

## Purpose
This is the authoritative handwritten flex specification for the expression lexer. It defines how CMake tokenizes arithmetic expressions for the companion Bison grammar and documents how to regenerate the generated lexer artifacts.

## Important APIs/Data Structures
- `YY_INPUT`: overridden to call `yyextra->LexInput(buf, max_size)`, making the parser helper the source of scanner input.
- `cmExprParserTokens.h`: imported so lexer actions can return `exp_*` token constants.
- `yylvalp->Number`: semantic value field assigned for numeric literals.
- `cmExprParserHelper` methods used directly from actions:
  - `LexInput`
  - `UnexpectedChar`
- Regex rules:
  - decimal integers `[0-9][0-9]*`
  - hexadecimal integers `0[xX][0-9a-fA-F][0-9a-fA-F]*`
  - operator and parenthesis tokens for `+ - * / % | & ^ ~ << >> ( )`

## Control Flow
The lexer ignores spaces and tabs, then attempts rules in order. Integer literals are converted with `std::stoll` and returned as `exp_NUMBER`. Single-character arithmetic and bitwise operators return the corresponding grammar token, while shift operators are recognized as two-character sequences. Any unmatched character falls to the catch-all rule, which reports the unexpected byte through the parser helper rather than consuming it into a dedicated token. Because the scanner is reentrant and fed through `YY_INPUT`, higher-level code fully controls where bytes come from.

## Dependencies
- Includes `cmExprParserHelper.h` for the helper object stored in `yyextra`.
- Includes `cmExprParserTokens.h` for token constants and semantic value definitions.
- Uses C++ standard conversion support via `std::stoll`.
- Suppresses clang-analyzer processing with a preprocessor guard, indicating analyzer friction around generated flex internals.

## Integration Points
- Generates `cmExprLexer.cxx` and `cmExprLexer.h`.
- Feeds tokens directly to the Bison grammar in `cmExprParser.y`.
- Depends on the helper object to provide input and error reporting, so it is tightly integrated with expression-evaluation driver code outside this subset.

## Risks
- Numeric parsing assumes all literals fit into `std::stoll`; oversized constants will rely on exception behavior outside explicit lexer handling.
- The catch-all error path does not return a token, so recovery behavior depends on what `UnexpectedChar` does in the helper.
- The grammar accepts only integers and a small operator set; any future syntax expansion must be coordinated with both this file and `cmExprParser.y`.

## Test/Build Signals
- The header comment gives the exact `flex` invocation and required post-processing steps for `cmExprLexer.h` and `cmExprLexer.cxx`, which is the clearest regeneration signal.
- The file is small and rule-driven, so lexer regressions are best detected by expression parsing tests that cover decimal, hexadecimal, precedence-sensitive operators, and invalid characters.
- The `__clang_analyzer__` guard suggests static-analysis compatibility has been a build concern for this lexer family.
