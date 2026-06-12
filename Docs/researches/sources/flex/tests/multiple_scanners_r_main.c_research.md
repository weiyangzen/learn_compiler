# Research: sources/flex/tests/multiple_scanners_r_main.c

## Purpose
This file is the reentrant coexistence harness for two generated scanners. It verifies that separate scanner handles, separate buffers, and shared output streams can coexist safely in one executable.

## Important APIs / Data Structures
Important interfaces are `S1_lex_init`, `S2_lex_init`, `S1_set_out`, `S2_set_out`, `S1_get_out`, `S1__scan_string`, `S2__scan_string`, `S1_lex`, `S2_lex`, `S1__delete_buffer`, `S2__delete_buffer`, `S1_lex_destroy`, and `S2_lex_destroy`. Key data structures are `yyscan_t scan1`, `scan2`, and two `yybuffer` handles.

## Control Flow
`main` initializes two scanners, points both at the same stdout stream, creates separate scan buffers from two string literals, and alternates calls to each lexer until both return `0`. It then deletes both buffers, destroys both scanners, and prints `TEST RETURNING OK.`.

## Dependencies
It depends on both generated reentrant scanner modules and headers.

## Integration Points
This harness is the explicit proof that prefixed reentrant scanners can share a process while keeping opaque scanner state isolated. It also demonstrates using one scanner’s output stream accessor to configure another.

## Risks
Returned token values are ignored, so the harness focuses on API coexistence rather than exact token semantics. Shared stdout is benign here but would not catch output ordering issues in more complex scanners.

## Test / Build Signals
Success requires clean initialization, interleaved scanning, proper buffer destruction, scanner teardown, and the final OK line.
