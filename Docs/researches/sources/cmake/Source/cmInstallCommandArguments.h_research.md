# Research: sources/cmake/Source/cmInstallCommandArguments.h

## Purpose
Declares the shared parser objects used by the install subsystem to represent generic and specialized argument groups.

## Important APIs/Data Structures
- `cmInstallCommandArguments` derives from `cmArgumentParser<void>`.
- Stored fields cover destination, component, rename, permissions, configurations, optional/exclude flags, namelink settings, and `TYPE`.
- `SetGenericArguments` enables fallback lookup from specialized sections into a generic argument block.
- `cmInstallCommandIncludesArgument` stores include directories from an `INCLUDES` section.
- `cmInstallCommandFileSetArguments` adds `FileSet` storage on top of generic install arguments.

## Control Flow
The header establishes a parse-then-finalize pattern. Callers bind keywords through the inherited parser, optionally attach generic fallback arguments, then query normalized values after `Finalize`.

## Dependencies
Depends on `cmArgumentParser` and `cmArgumentParserTypes`, plus standard string/vector types and a forward declaration of `cmMakefile`.

## Integration Points
Used throughout `cmInstallCommand.cxx` to parse both top-level install signatures and nested artifact subsections.

## Risks
The class stores both raw parsed state and normalized string caches, so callers must respect the `Finalize` contract before using outputs. The fallback pointer also introduces ordering assumptions.

## Test/Build Signals
Compile-time signal is modest. Runtime coverage should ensure bindings, fallback behavior, and finalization remain consistent as keywords evolve.
