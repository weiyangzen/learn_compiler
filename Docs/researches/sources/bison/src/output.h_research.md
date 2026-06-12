# Research: sources/bison/src/output.h

## Purpose
This header declares the single public entry point for final parser-code emission. It keeps the code-generation stage behind a minimal interface because all preparatory details live inside `output.c`.

## Important APIs/Data Structures
The only exported API is `output()`. No new structures or globals are declared here.

## Control Flow
There is no executable logic in the header. The phase contract is that callers invoke `output()` after grammar analysis, conflict resolution, table generation, and output filename computation are complete.

## Dependencies
The header is intentionally standalone and does not include any additional project headers.

## Integration Points
`main.c` uses this header to trigger parser and table emission into the configured output files. The implementation behind this interface then interacts with muscles, skeletons, tables, and scanners.

## Risks
The API is deceptively small relative to the amount of global state it depends on. Misordered invocation is the main danger; callers must know that `output()` expects the full frontend pipeline to have already populated tables and generation settings.

## Test/Build Signals
`local.mk` includes the header and implementation in the main build. Validation is entirely integration-driven: generated parser files must be complete and syntactically valid after `output()` runs.
