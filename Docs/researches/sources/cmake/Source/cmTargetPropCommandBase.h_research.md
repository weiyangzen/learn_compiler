# Research: sources/cmake/Source/cmTargetPropCommandBase.h

## Purpose
Declares the reusable base class for target property commands that accept a target name followed by scoped content blocks.

## Important APIs/Data Structures
Important public API is `HandleArguments`. `ArgumentFlags` exposes parser features for `BEFORE`, `AFTER`, `SYSTEM`, and `REUSE_FROM`. Subclasses must supply `HandleMissingTarget`, `HandleDirectContent`, and `Join`, and may override `HandleInterfaceContent` or `PopulateTargetProperties`.

## Control Flow
The header defines the extension points: the base class owns common parsing and target validation, while subclasses specialize how direct values are normalized and stored.

## Dependencies
Depends only on forward declarations for `cmExecutionStatus`, `cmMakefile`, and `cmTarget`, plus standard string/vector types.

## Integration Points
All target property command implementations in this subset include this header and inherit from the class to reduce duplicated parser logic.

## Risks
The virtual contract is narrow but central. Changing argument-flag semantics or protected method signatures would force coordinated updates across many command files.

## Test/Build Signals
Compile-time breakage is the main immediate signal. Runtime tests should cover each flag combination because the header makes clear that derived commands can opt into different parser branches.
