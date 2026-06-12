# Research: sources/distcc/src/h_compile.c

## Purpose
- Standalone helper for probing compile/dependency freshness logic from the command line.

## Important APIs/Data Structures
- Only exported behavior is through `main`.
- Calls unlisted compile helpers such as `dcc_fresh_dependency_exists` and `dcc_discrepancy_filename`.
- Uses simple argument parsing and stdout reporting, not custom structs.

## Control Flow
- Initializes verbose tracing/logging.
- Validates arguments, parses optional numeric modes, and calls the dependency-check helper.
- Prints results and frees any discrepancy filename returned by the helper.

## Dependencies
- Depends on `compile.h`, tracing, and utility infrastructure not included in the work item.
- Uses libc parsing functions such as `strtol`.

## Integration Points
- Intended for developers validating dependency freshness behavior outside the full distcc client flow.
- Mirrors logic that would affect whether a compilation can reuse existing outputs.

## Risks
- Because the real compile logic is outside the listed files, this harness can only be understood as a front end to another subsystem.
- CLI parsing is thin and likely trusts caller discipline.

## Test/Build Signals
- The standalone `main` is a direct build signal for the compile helper API.
- This looks like a regression aid for a narrow subsystem rather than production runtime code.
