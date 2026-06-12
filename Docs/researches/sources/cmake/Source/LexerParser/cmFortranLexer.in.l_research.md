# Research: sources/cmake/Source/LexerParser/cmFortranLexer.in.l

## Purpose
This is the authoritative handwritten flex specification for the Fortran lexer. It defines tokenization rules for Fortran source and related preprocessor dialects, manages string-literal sub-states, and documents how to regenerate the generated lexer artifacts.

## Important APIs/Data Structures
- Start conditions:
  - `%s free_fmt fixed_fmt` for Fortran source format modes
  - `%x str_sq str_dq` for single- and double-quoted string scanning
- `YY_INPUT`: overridden to call `cmFortranParser_Input(yyextra, buf, max_size)`.
- Parser helper hooks:
  - `cmFortranParser_StringStart`
  - `cmFortranParser_SetOldStartcond`
  - `cmFortranParser_GetOldStartcond`
  - `cmFortranParser_StringAppend`
  - `cmFortranParser_StringEnd`
  - `cmFortranParser_FilePop`
- Semantic value writes:
  - `yylvalp->string = strdup(...)` for string tokens and generic words
- Token classes include:
  - string and `UNTERMINATED_STRING`
  - statement boundaries `EOSTMT`
  - preprocessor directives like `CPP_INCLUDE`, `CPP_DEFINE`, `F90PPR_IFDEF`, `COCO_INCLUDE`
  - structural tokens `COMMA`, `DCOLON`, `COLON`, `LPAREN`, `RPAREN`, `ASSIGNMENT_OP`
  - language keywords `END`, `INCLUDE`, `INTERFACE`, `MODULE`, `SUBMODULE`, `USE`
  - generic identifier `WORD`
  - fallback `GARBAGE`

## Control Flow
The lexer begins in `INITIAL` and switches into string sub-states when quotes are encountered, remembering the originating format state so it can return correctly after string termination. Continued strings are handled differently for free-format and fixed-format source, using ampersand and column-sensitive rules. Comments and line endings collapse to `EOSTMT`, making statement boundaries explicit to downstream parsing. Preprocessor directives are recognized only at line starts, with separate patterns for C preprocessor, F90PPR, and COCO forms. Keywords are matched case-insensitively by explicit character classes, while general identifiers become `WORD`. At EOF, the lexer asks `cmFortranParser_FilePop` whether another source buffer should be resumed, enabling nested include processing.

## Dependencies
- Includes `cmFortranParser.h` and `cmFortranParserTokens.h`.
- Requires helper-side ownership of input sourcing, string accumulation, old start-condition storage, and file-stack management.
- Uses C library string helpers such as `strdup`, `strchr`, and `strlen`.
- Wrapped in `#ifndef __clang_analyzer__`, signaling analyzer issues around the flex-generated internals.

## Integration Points
- Generates `cmFortranLexer.cxx` and `cmFortranLexer.h`.
- Supplies tokens and semantic strings to the Fortran parser/token consumer outside this subset.
- The `cmFortranLexer_GetCurrentBuffer` helper at the end is an explicit integration hook for external code that needs the current flex buffer.

## Risks
- The rule set mixes language lexing, preprocessing directives, and include-stack behavior in one scanner, which increases coupling and makes regressions easy when changing one area.
- Fixed-format continuation handling is especially brittle because it depends on column positions and prior start conditions.
- Returned strings are heap-allocated with `strdup`; downstream ownership must be consistent to avoid leaks.
- `GARBAGE` fallback and catch-all character return paths can expose parser behavior to malformed inputs in subtle ways.

## Test/Build Signals
- The source comments provide the exact `flex` command and post-processing edits required for regeneration.
- Good tests should cover quoted strings, continued strings in both source formats, comments, preprocessor directives, include-stack EOF behavior, keyword recognition, and malformed-token fallback.
- The explicit origin note referencing `makedepf90` and relicensing history is a maintenance signal that behavior may intentionally preserve legacy Fortran dependency-scanning semantics.
