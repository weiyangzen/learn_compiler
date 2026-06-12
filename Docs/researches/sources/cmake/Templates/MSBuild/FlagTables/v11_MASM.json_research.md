# Research: sources/cmake/Templates/MSBuild/FlagTables/v11_MASM.json

## Purpose
This file defines the Visual Studio 2012 (`v11`) MSBuild flag table for MASM. It maintains the assembler option mapping needed for `v11` project generation.

## Important APIs/data structures
- The JSON array has 40 entries across 23 properties.
- Entry schema is `name`, `switch`, `comment`, `value`, and `flags`.
- Property families include case preservation, warning levels, packing alignment, calling convention, error reporting, listing/preprocessing outputs, safe exception handlers, public symbol behavior, debug info, compatibility modes, syntax-only checking, definitions, include paths, browse output, object output, and listing file output.
- `flags` remain `UserValue` and `SemicolonAppendable`.

## Control flow
- The file is data only.
- Consumers translate assembler switches into MSBuild properties for parsing and generation purposes.
- Structure is effectively the same as `v10`, so selection is mainly controlled by the external generator version path.

## Dependencies
- It depends on the common flag-table reader and MASM support code.
- Switch semantics track the VS 2012 assembler integration model.

## Integration points
- It supports assembly language participation in generated `v11` Visual Studio projects.
- Its reuse of shared property patterns helps keep assembler configuration compatible with project-wide include/define handling.

## Risks
- Near-duplication across versions can cause maintenance skew.
- If appendable fields are mishandled, assembler-specific include paths and macro definitions will degrade quietly.

## Test/build signals
- The file has no internal tests.
- Correct MASM project settings and generated assembler invocations are the main external build signals.
