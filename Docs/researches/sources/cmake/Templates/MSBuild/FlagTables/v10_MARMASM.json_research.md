# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_MARMASM.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for the ARM Microsoft assembler tool (`MARMASM`). It maps ARM assembly command-line switches into normalized tool properties.

## Important APIs/data structures
- The JSON array has 18 entries across 15 properties.
- Entries follow the shared schema `name`, `switch`, `comment`, `value`, and `flags`.
- Property families include instruction mode selection, Thumb-2 restrictions, error reporting, redirected error output, function overrides, debug info generation, machine type, escape/logo/warning controls, object output, IT block handling, source linking, and command-line-via-file support.
- `flags` are almost entirely absent except for `UserValue` on argument-carrying properties such as error redirection, machine selection, or object output.

## Control flow
- The file contributes no executable logic.
- Consumer code matches ARM assembler switches such as `16`, `32`, `coff_thumb2_only`, `g`, or `nologo` and sets MSBuild tool properties accordingly.
- Payload-bearing entries rely on direct user values rather than enumerated states.

## Dependencies
- It depends on the common MSBuild flag table infrastructure.
- Its semantics assume the ARM assembler tool syntax used by the `v10` Visual Studio environment.

## Integration points
- It expands CMake’s ability to round-trip or generate specialized assembly tool settings in Visual Studio projects targeting ARM.
- The presence of `CommandLineArgumentsViaFile` hints at integration with response-file-based invocation when argument lists are large.

## Risks
- The table is small and specialized, so feature gaps are likely if the assembler supports options not represented here.
- Numeric-looking switch names like `16` and `32` require the consumer to preserve exact matching semantics.

## Test/build signals
- There are no direct tests in the file.
- Failures would likely emerge as broken assembly tool configuration in ARM Visual Studio projects rather than as generic generator errors.
