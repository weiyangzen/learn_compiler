# Research: sources/coccinelle/tools/spgen/source/Makefile

## Purpose
Bridges the local `spgen/source` directory to the repository’s higher-level build rules for bytecode and native binaries.

## Important APIs/Data Structures
- Targets: `all`, `all.opt`, `clean`, `spgen`, `spgen.opt`
- Recursive invocations into `../../..`

## Control Flow
`all` and `all.opt` delegate to top-level `tools/spgen/source/spgen` and `spgen.opt` targets; `clean` delegates to `clean-spgen`.

## Dependencies
Requires the top-level build system to expose matching targets.

## Integration Points
Used by the parent `tools/spgen/Makefile` to keep source-directory builds aligned with project-wide compilation logic.

## Risks
This file contains no local build recipe details, so any breakage in top-level target names or path assumptions breaks the subtree build.

## Test/Build Signals
Only build signals are recursive make success/failure codes.
