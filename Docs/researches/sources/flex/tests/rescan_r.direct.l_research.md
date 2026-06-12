# Research: sources/flex/tests/rescan_r.direct.l

## Purpose
This is the reentrant variant of the direct rescan test. It validates both scanner reuse with a persistent `yyscan_t` handle and creation of a fresh scanner per pass, covering two lifecycle models in one test.

## Important APIs/Data Structures
Important APIs include `yy_push_state`, `yy_pop_state`, `yy_top_state`, `testlex_init`, `testlex_destroy`, `testset_in`, and `testset_out`, all taking an explicit `yyscanner`. The core runtime structure is `yyscan_t`, plus a single exclusive start condition `STATE_1`.

## Control Flow
The lexical rules mirror the non-reentrant test: `0` pushes `STATE_1`, `1` pops it, and other characters return values derived from current state. `main()` first reuses one initialized scanner across four rewound scans, then runs a second phase that creates and destroys a new scanner for each pass, printing status banners around both phases.

## Dependencies
It depends on the reentrant Flex backend, `config.h`, standard I/O, and the runtime input file `rescan_r.direct.txt`. The `%option reentrant` setting is central because every generated API call is scanner-handle based.

## Integration Points
Like the non-reentrant direct test, it expects a filename argument and therefore aligns with direct wrappers instead of stdin redirection. Its output messages also serve as human-readable checkpoints in test logs.

## Risks
This file is exposed to regressions in scanner allocation, reentrant state reset, and start-condition stack isolation across scanner instances. The second phase is especially valuable because it distinguishes reuse bugs from constructor/destructor bugs.

## Test/Build Signals
Positive runtime signals are `Test 1 OK`, `Test 2 OK`, and `TEST RETURNING OK.` after compilation. Failures will surface as state corruption, bad API generation, or file-open errors.
