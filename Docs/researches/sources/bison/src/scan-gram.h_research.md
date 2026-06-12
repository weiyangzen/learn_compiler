# Research: sources/bison/src/scan-gram.h

Purpose
- Declares the public lifecycle and tokenization entry points for the Bison grammar scanner.

Important APIs/Data Structures
- Declares `gram_scanner_open`, `gram_scanner_close`, `gram_scanner_free`, and `gram_scanner_last_string_free`.
- Defines `GRAM_LEX_DECL` and declares `gram_lex`.

Control Flow
- The intended flow is open the grammar file, repeatedly call `gram_lex`, optionally free the last temporary string between tokens, close the scanner input, then free scanner-owned storage.

Dependencies
- Depends on parser-generated token/value types such as `GRAM_STYPE` and `location` being visible where included.
- Assumes a generated scanner implementation will provide the declared functions.

Integration Points
- Sits between the Flex lexer and the grammar parser, providing the token stream for Bison's own grammar reader.

Risks
- The API is tightly coupled to the parser's semantic value type and to scanner global state; incorrect call ordering can leak storage or leave Flex buffers alive longer than intended.

Test/Build Signals
- Build failures generally indicate mismatches between generated parser types and scanner declarations.
- Scanner lifecycle tests should ensure strings and file handles are reclaimed correctly across open/close/free paths.
