# Research: sources/bison/src/print.h

## Purpose
`print.h` is the public declaration for Bison's verbose text report generator.

## Important APIs/Data Structures
- `void print_results(void);` is the only exported symbol.
- No public data structures are declared.

## Control Flow
- The header enables the report orchestration layer to invoke text report generation after parser analysis has completed.

## Dependencies
- None are exposed directly; implementation dependencies remain confined to `print.c`.

## Integration Points
- Included wherever the build/report pipeline decides whether to emit the verbose state report.
- Keeps callers isolated from the large set of automaton/reporting headers used internally.

## Risks
- Minimal; only declaration drift against `print.c` is relevant.

## Test/Build Signals
- Build failures would indicate a signature mismatch.
- Runtime validation comes from successful creation of the verbose report file and the expected text content.
