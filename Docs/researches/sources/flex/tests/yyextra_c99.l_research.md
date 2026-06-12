# Research: sources/flex/tests/yyextra_c99.l

## Purpose
This scanner validates `yyextra` support on the C99 backend by storing every input character in caller-defined extra state, then emitting the buffered copy. It checks that generated extra-data accessors work with a dynamic user-managed structure.

## Important APIs/Data Structures
The central data structure is `struct Buffer`, which tracks `curr_len`, `max_len`, `grow_len`, and `data`. Important APIs are `testlex_init`, `testset_in`, `testset_out`, `testset_extra`, `testget_extra`, `testlex`, and `testlex_destroy`, with `%option extra-type="struct Buffer *"` declaring the extra payload type.

## Control Flow
The only lexer rule matches every character and calls `append_char(yytext[0], yyscanner)`. `main()` allocates the initial buffer, attaches it as extra data, lexes stdin to completion, retrieves the final buffer via `testget_extra`, writes its contents to stdout, frees memory, and destroys the scanner. `append_char()` grows the buffer by allocating a replacement object and copying old contents whenever capacity is exhausted.

## Dependencies
It depends on the C99 backend, `config.h`, standard allocation routines, and a test harness that compares output back to the input fixture `yyextra.txt`. It also depends on Flex generating extra-data accessors for the chosen prefix.

## Integration Points
This file pairs naturally with `yyextra.txt` and with wrapper logic that pipes or passes input to the scanner. It also serves as a backend-comparison case against the non-C99 sibling.

## Risks
The user-managed growth strategy copies into a new `struct Buffer` instead of using `realloc`, so bugs in copying or state replacement would corrupt output. The test also assumes scanner actions see each byte exactly once, including CR and LF.

## Test/Build Signals
Successful behavior is exact replay of input through stdout and clean process exit. Build success additionally confirms that the C99 backend emits the expected extra-data API surface.
