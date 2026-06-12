# Research: sources/distcc/src/h_issource.c

## Purpose
- Developer utility for checking whether a filename is treated as source and/or preprocessed input by distcc’s filename heuristics.

## Important APIs/Data Structures
- Single `main` function.
- Calls `dcc_is_source` and `dcc_is_preprocessed`.

## Control Flow
- Requires exactly one filename argument.
- Prints a two-part classification result based on the filename helper predicates.

## Dependencies
- Depends on the classification functions implemented in `filename.c`.
- Uses shared tracing/logging headers plus standard output.

## Integration Points
- Lets developers verify the same file-type classification used by argument scanning and local/remote compile decisions.

## Risks
- Extension-only classification means the tool cannot capture compiler-language flags or unusual toolchain behavior.
- Output is descriptive but not machine-contractual.

## Test/Build Signals
- Direct smoke test for the exported classification helpers.
- Lightweight standalone build target rather than production code.
