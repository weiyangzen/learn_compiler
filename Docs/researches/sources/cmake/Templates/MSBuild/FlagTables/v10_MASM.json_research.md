# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_MASM.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for the Microsoft Macro Assembler (`MASM`). It translates assembler switches to MSBuild property/value settings for project generation and parsing.

## Important APIs/data structures
- The file is a JSON array with 40 entries covering 23 property names.
- Each entry has `name`, `switch`, `comment`, `value`, and `flags`.
- Key property families include identifier case preservation, warning level, packing alignment, calling convention, error reporting, banner suppression, preprocessing/listing outputs, safe exception handlers, symbol table and conditional-listing behavior, warning-as-error mode, symbol visibility, debug information, MASM 5.1 compatibility, syntax-only checking, preprocessor definitions, include paths, browse output, object output, and assembled listing output.
- `flags` are `UserValue` and `SemicolonAppendable`, mainly for include paths and definitions.

## Control flow
- The file is declarative lookup data only.
- External code maps switches such as `Cp`, `W3`, `Zp8`, `safeseh`, `Fo`, or `I` into corresponding tool properties.
- Repeated property names encode enumerated settings rather than sequence-sensitive operations.

## Dependencies
- It depends on the shared flag-table parser and on MASM-specific generator support in CMake.
- Switch semantics align with the Visual Studio 2010 MASM tool integration.

## Integration points
- It allows MASM options to participate in the same MSBuild property model used for higher-level project generation.
- The overlap with C/C++ concepts like warning levels and include paths helps unify tool settings across mixed-language Windows targets.

## Risks
- Assembler option coverage is limited to the represented switches; niche MASM options may require fallback additional-options paths.
- List-oriented fields must be merged correctly to avoid dropping definitions or include directories.

## Test/build signals
- The file has no direct tests.
- Generator regressions would show up as incorrect MASM sections in Visual Studio project files or mismatched assembler command lines during builds.
