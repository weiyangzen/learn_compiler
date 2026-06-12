# Research: sources/distcc/src/h_scanargs.c

## Purpose
- Standalone tool for exercising compiler detection and command-line argument scanning.

## Important APIs/Data Structures
- Contains `main` only.
- Calls `dcc_find_compiler` from `implicit.c` and an unlisted `dcc_scan_args` parser.
- Prints derived input/output filenames and rewritten argv vectors.

## Control Flow
- Enables debug tracing, validates usage, resolves the implicit compiler position, then passes the resulting argv to the scan helper.
- Reports parse results directly to stdout.

## Dependencies
- Depends on `implicit.h`, shared utilities, and unlisted scan/argv formatting helpers.
- Uses no custom structs locally.

## Integration Points
- Mirrors a critical early stage of distcc client processing: identify the compiler invocation and classify its arguments before scheduling.

## Risks
- Because the real scan logic is outside this file subset, the harness mainly documents expected calling convention.
- Argument parsing tools are usually brittle around edge cases, so standalone coverage is useful but incomplete.

## Test/Build Signals
- Clear regression/debug target for argument scanning.
- Link-time success is valuable because parser APIs tend to evolve with new compiler flags.
