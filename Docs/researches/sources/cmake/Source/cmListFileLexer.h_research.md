# Research: sources/cmake/Source/cmListFileLexer.h

## Purpose

This header declares the C-facing lexer interface used to tokenize CMake listfiles. It provides an opaque lexer type, token/buffer setup functions, token kinds, BOM reporting, and token inspection helpers for parser code.

## Important APIs and Data Structures

- `enum cmListFileLexer_Type_e` enumerates token categories:
  - structural tokens such as `Space`, `Newline`, `Identifier`, `ParenLeft`, `ParenRight`
  - argument tokens such as `ArgumentUnquoted`, `ArgumentQuoted`, `ArgumentBracket`
  - comment and error tokens such as `CommentBracket`, `BadCharacter`, `BadBracket`, `BadString`
- `struct cmListFileLexer_Token_s`
  - Carries token type, raw text pointer, text length, and source `line`/`column`.
- `enum cmListFileLexer_BOM_e`
  - Reports no BOM or specific UTF BOM variants from file input.
- `struct cmListFileLexer_s`
  - Forward-declared opaque lexer state.
- Exported functions:
  - `cmListFileLexer_New`
  - `cmListFileLexer_SetFileName`
  - `cmListFileLexer_SetString`
  - `cmListFileLexer_Scan`
  - `cmListFileLexer_GetCurrentLine`
  - `cmListFileLexer_GetCurrentColumn`
  - `cmListFileLexer_GetTypeAsString`
  - `cmListFileLexer_Delete`

## Control Flow

1. Client code allocates an opaque lexer with `cmListFileLexer_New`.
2. The input source is configured either from a filename via `cmListFileLexer_SetFileName` or from an in-memory buffer via `cmListFileLexer_SetString`.
3. Callers repeatedly invoke `cmListFileLexer_Scan` until it returns null, consuming one token at a time.
4. On demand, callers query current lexer position or format token types for diagnostics with `GetCurrentLine`, `GetCurrentColumn`, and `GetTypeAsString`.
5. The lexer instance is eventually destroyed with `cmListFileLexer_Delete`.

## Dependencies

- Uses only `<stddef.h>` in the public interface, keeping the lexer ABI C-compatible.
- Exposes `extern "C"` guards so C++ code such as `cmListFileCache.cxx` can link against the lexer implementation while preserving a C ABI.

## Integration Points

- `cmListFileCache.cxx` is the direct consumer in this file set: it uses the lexer to parse listfiles, inspect token kinds, report readable token names, and validate BOMs.
- The opaque-struct pattern means the actual lexer implementation can be generated or maintained separately without leaking internal data structures into parser code.

## Risks

- The token text pointer is raw `char*` storage owned by the lexer. Consumers must not assume lifetime beyond the lexer/token iteration contract.
- File and string setup return integer success/failure codes rather than typed results, so callers must rigorously check them before scanning.
- Error-token categories (`BadCharacter`, `BadBracket`, `BadString`) are exposed generically; the richer meaning depends on parser-side diagnostics.

## Test and Build Signals

- The stable C ABI is a strong build signal: mismatches between declaration and implementation will surface at compile or link time across C and C++ boundaries.
- Token-type coverage and BOM reporting are the key runtime behaviors that parser tests indirectly validate.
