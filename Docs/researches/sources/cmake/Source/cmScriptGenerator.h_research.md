# Research: sources/cmake/Source/cmScriptGenerator.h

## Purpose
Declares the base support class used by generators that emit CMake script code, especially configuration-aware install/test scripts.

## Important APIs/data structures
Defines `cmScriptGeneratorIndent`, `cmScriptGeneratorQuoted`, and the abstract-ish `cmScriptGenerator` base with generation hooks and shared configuration state.

## Control flow
The header exposes a template method structure: callers invoke `Generate`, base code handles configuration dispatch, and subclasses override `GenerateScript`, `GenerateScriptActions`, `GenerateScriptForConfig`, or `GenerateScriptNoConfig` as needed.

## Dependencies
Uses standard I/O/string/vector headers and `cm::string_view`.

## Integration points
Subclasses in other generator files inherit this class to share branching and quoting behavior while specializing the emitted script body.

## Risks
Several members (`ConfigurationName`, `ConfigurationTypes`, `ActionsPerConfig`) are mutable generation-time state, so subclass code must respect the expected lifecycle and not cache stale values across calls.

## Test/build signals
The virtual hook surface signals that most behavioral testing should happen in subclasses, but base-class tests remain valuable for quoting and config-branch generation.
