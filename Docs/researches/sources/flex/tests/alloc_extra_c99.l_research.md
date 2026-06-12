# Research: sources/flex/tests/alloc_extra_c99.l

## Purpose
This scanner verifies that the C99 backend preserves `yyextra` across initialization, custom allocation, and normal token processing. It specifically checks that `yylex_init_extra` passes the caller-supplied `struct Check` through allocator hooks before general scanning starts.

## Important APIs / Data Structures
The key data structure is `struct Check { char foo; char *bar; char qux; }`, stored as scanner extra data via `%option extra-type="struct Check *"`. Important APIs are `yylex_init_extra`, `yyget_extra`, `yyset_in`, `yyset_out`, `yyalloc`, `yylex`, and `yylex_destroy`.

## Control Flow
`main` seeds the `Check` instance, initializes the scanner with `yylex_init_extra`, binds stdio streams, and runs an explicit `check_extra` before lexing. During initialization flex calls the user-provided `yyalloc`; that function retrieves `yyextra`, populates `bar` if needed, revalidates the struct, and delegates storage to `malloc`. The sole scanner rule matches every character and newline and re-runs `check_extra`.

## Dependencies
The file includes `stdio.h`, `stdlib.h`, and `config.h`, and it implicitly relies on generated flex C99 support types such as `yyscan_t`. `check_extra` also uses `strcmp`, so successful compilation depends on the generated environment or headers making that available.

## Integration Points
This file integrates flex option handling across `emit="c99"`, `extra-type`, and `noyyalloc`. It pairs with `alloc_extra.txt` as runtime input and with the build harness that compiles generated scanner code and checks for clean execution.

## Risks
The test only validates one custom allocator entry point and one extra-data layout. It can miss bugs in `yyrealloc`/`yyfree`, ABI mismatches in other backends, or latent header issues such as the undeclared `strcmp` if the toolchain is permissive.

## Test / Build Signals
Successful signals are: generated scanner compiles in C99 mode, initialization calls the replacement allocator without crashing, repeated input scanning does not trip any assertions, and the process exits `0`. Any stderr message from `check_extra` is a hard failure.
