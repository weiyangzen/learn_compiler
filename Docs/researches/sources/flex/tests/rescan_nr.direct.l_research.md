# Research: sources/flex/tests/rescan_nr.direct.l

## Purpose
This scanner exercises direct rescanning behavior for the non-reentrant backend. It validates that a scanner using start-condition stack operations can be rewound to the start of the same file multiple times with `rewind()` and fresh `testset_in()` calls.

## Important APIs/Data Structures
Key APIs are `yy_push_state`, `yy_pop_state`, `yy_top_state`, `testset_in`, `testset_out`, `testlex`, and `testlex_destroy`. The lexer defines one exclusive start condition, `STATE_1`, and uses standard `FILE *` input state as the main runtime structure.

## Control Flow
In `INITIAL`, matching `0` pushes `STATE_1`; all other characters return `1`. In `STATE_1`, matching `1` pops the state and other characters return `yy_top_state() + 1`. `main()` opens the input file, then runs four full scan passes by rewinding the file, reassigning it as input, lexing to exhaustion, and destroying scanner state after each pass.

## Dependencies
It depends on Flex's non-reentrant C skeleton, `config.h`, standard I/O, and the generated `test*` prefixed API from `%option prefix="test"`. It also depends on `rescan_nr.direct.txt` as runtime input.

## Integration Points
The test integrates with direct execution wrappers rather than stdin-only flows because `main()` explicitly expects a filename argument. The generated executable fits the `*.direct.*` pattern used alongside `testwrapper-direct.sh`.

## Risks
The test is sensitive to cleanup semantics between repeated scans. Regressions in buffer reset, start-condition stack persistence, or `testlex_destroy()` could produce false state carryover across passes.

## Test/Build Signals
Successful build requires correct generation of the prefixed non-reentrant API. Runtime signals are four successful rescan cycles followed by `TEST RETURNING OK.` with no file-open failure.
