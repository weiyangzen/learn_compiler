# Research: sources/gcc/gcc/m2/gm2-compiler/M2Batch.def

## Purpose
This module manages the queue of source modules pending compilation and the bookkeeping that maps module symbols to associated source files.

## Important APIs/Data Structures
The main public callback type is `DoProcedure = PROCEDURE (CARDINAL)`. The API creates queued source entries by module kind (`MakeDefinitionSource`, `MakeImplementationSource`, `MakeProgramSource`), consumes them (`GetSource`), exposes discovery order (`GetModuleNo`), tests module visibility (`IsModuleKnown`, `IsSourceSeen`, `IsModuleSeen`), associates filenames with symbols (`AssociateDefinition`, `GetDefinitionModuleFile`, `AssociateModule`, `GetModuleFile`), supports lookups (`LookupModule`, `LookupOuterModule`, `Get`), and offers traversal/debugging (`ForeachSourceModuleDo`, `DisplayModules`).

## Control Flow
During parsing or dependency discovery, callers register referenced modules through one of the `Make...Source` procedures. The module deduplicates work and enqueues only unseen modules. Later compilation orchestration pulls the next pending symbol with `GetSource`, while lookup helpers connect names back to symbol IDs and associated filenames.

## Dependencies
It depends on `DynamicStrings.String` for file names and `NameKey.Name` for module names.

## Integration Points
This module is a core coordination layer between import discovery, module scheduling, and file-resolution logic. It is also the point where preprocessed or temporary definition-module filenames can be attached back to a module symbol.

## Risks
Queueing and deduplication bugs here would cascade into missing or repeated compilations. The distinction between "known," "seen," and "queued" modules is subtle and likely important for multi-pass behavior.

## Test/Build Signals
Key signals are one-time queuing of repeated imports, stable module-number ordering for pass-1 discovery, and correct retrieval of associated source/definition filenames. Build failures are likely to be high visibility because the compile scheduler depends directly on this interface.
