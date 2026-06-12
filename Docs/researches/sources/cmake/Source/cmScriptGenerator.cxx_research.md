# Research: sources/cmake/Source/cmScriptGenerator.cxx

## Purpose
Implements the shared base logic for generating install/test scripts with optional per-configuration branching.

## Important APIs/data structures
Key pieces are `cmScriptGenerator::Generate`, `Quote`, `CreateConfigTest`, `GeneratesForConfig`, `GenerateScriptActionsOnce`, and `GenerateScriptActionsPerConfig`. Supporting types `cmScriptGeneratorIndent` and `cmScriptGeneratorQuoted` format indentation and quoting.

## Control flow
`Generate` stores the active configuration context and dispatches to `GenerateScript`. `Quote` picks either plain quotes or bracket quotes depending on whether the text contains shell-sensitive characters. Configuration tests are generated as case-insensitive regexes by `cmScriptGeneratorEncodeConfig`. Script emission then chooses between one shared action block or per-config conditional blocks, with optional `else()` handling for no-config cases in multi-config generators.

## Dependencies
Uses `cmSystemTools::UpperCase` for configuration matching and `cmStringAlgorithms` for string assembly.

## Integration points
This is a reusable base class for generator subclasses that emit CMake script fragments for installation, testing, or similar runtime script phases.

## Risks
Quoting and regex generation are subtle compatibility points because emitted text becomes executable CMake script. Per-config generation depends on `ConfigurationTypes` being set before use, which is enforced by convention in `Generate`.

## Test/build signals
The abstract hooks (`GenerateScriptForConfig`, `NeedsScriptNoConfig`, `GenerateScriptNoConfig`) indicate subclasses provide the real content, so coverage should focus on emitted control-flow structure and quoting edge cases.
