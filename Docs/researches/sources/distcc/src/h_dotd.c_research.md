# Research: sources/distcc/src/h_dotd.c

## Purpose
- Command-line harness for the `.d` dependency-file parser helper.

## Important APIs/Data Structures
- Contains a single `main`.
- Calls `dcc_get_dotd_info` from unlisted `dotd.h` APIs and prints the parsed result.

## Control Flow
- Sets warning-level tracing, checks usage, optionally switches behavior based on arguments, and runs the parser helper.
- Prints extracted dependency information for manual inspection.

## Dependencies
- Depends on `dotd.h` plus distcc tracing support.
- All substantive dependency parsing lives outside this file.

## Integration Points
- Serves as a thin developer-facing entry point for validating dependency-file behavior that likely feeds compile scheduling logic.

## Risks
- Limited error handling and no abstraction beyond CLI-to-helper invocation.
- Any parser contract changes in `dotd.h` will break the tool immediately.

## Test/Build Signals
- Strong signal of manual regression testing for dependency parsing.
- Build success ensures the parser API still matches the harness expectations.
