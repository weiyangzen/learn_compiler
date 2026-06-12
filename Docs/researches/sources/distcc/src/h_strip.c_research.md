# Research: sources/distcc/src/h_strip.c

## Purpose
- CLI harness for testing the removal of client-local-only arguments from a compiler command line.

## Important APIs/Data Structures
- Single `main`.
- Calls unlisted `dcc_strip_local_args` and formats the resulting argv with `dcc_argv_tostr`.

## Control Flow
- Requires at least one argument.
- Passes the argv array to the stripping helper, then prints the rewritten command line if successful.

## Dependencies
- Depends on unlisted argument-rewrite helpers from the distcc utility layer.
- Uses shared logging and standard output only.

## Integration Points
- This tool validates transformations that likely occur before sending a compile request to a remote host.

## Risks
- The harness itself adds no semantic checks; it just exposes the transformed argv.
- Stability depends on the exact policy encoded in the hidden stripping helper.

## Test/Build Signals
- Strong sign that argument rewriting is subtle enough to need direct inspection.
- Standalone binary serves as a manual regression aid.
