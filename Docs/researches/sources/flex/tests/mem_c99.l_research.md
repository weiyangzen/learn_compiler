# Research: sources/flex/tests/mem_c99.l

## Purpose
This scanner is the C99-backend memory instrumentation test. It overrides all flex allocation hooks and records live allocations so the test can prove that stack growth and buffer growth do not leak memory.

## Important APIs / Data Structures
Key pieces are `%option emit="c99" bufsize=8`, `%option noyyalloc noyyrealloc noyyfree`, the `parens` start condition, and the allocation bookkeeping structures `struct memsz`, `ptrs`, `nptrs`, `arrsz`, and `total_mem`. Important APIs are `yyalloc`, `yyrealloc`, `yyfree`, `yylex_init`, `yyset_in`, `yyset_out`, `yylex`, and `yylex_destroy`.

## Control Flow
The scanner starts with a deliberately tiny `YY_BUF_SIZE` to force reallocation. In `INITIAL`, `(` pushes the `parens` state, `len=[0-9]+` announces an upcoming long token, and filler text is ignored. In `parens`, nested `(` pushes again and `)` pops. The custom allocation hooks wrap `malloc`, `realloc`, and `free`, update the tracking table, print detailed traces, and abort if asked to reallocate or free an unknown pointer. `main` initializes tracking state, runs the scanner, destroys it, frees the bookkeeping array, and fails if any allocation remains outstanding.

## Dependencies
The file depends on `config.h`, the flex C99 runtime types such as `yyscan_t`, and standard C allocation/stdio functions.

## Integration Points
It integrates with `mem.txt`, whose structure is tuned to force both state-stack and input-buffer growth. It also validates C99 backend support for custom allocator signatures that include `yyscan_t`.

## Risks
The tracking array itself uses plain `realloc` and is not monitored, so the test focuses on scanner-managed allocations, not all process allocations. The debug prints are verbose and can make failures noisy.

## Test / Build Signals
Success requires visible allocation, reallocation, and free traces that end with `nptrs == 0` and `total_mem == 0`, followed by `TEST RETURNING OK.`. Any leak report or unknown-pointer error is a test failure.
