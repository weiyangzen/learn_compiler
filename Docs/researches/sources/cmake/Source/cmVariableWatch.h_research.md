# Research: sources/cmake/Source/cmVariableWatch.h

## Purpose
Defines the `cmVariableWatch` class, which lets CMake subsystems register callbacks for variable accesses.

## Important APIs/Data Structures
The header introduces the `AccessType` enum, `WatchMethod` and `DeleteData` callback signatures, the public watch-management methods, and the internal `Pair` ownership record. `WatchMap` associates variable names with vectors of shared callback records.

## Control Flow
No executable flow lives here, but the API makes callback lifetime rules explicit: `Pair` owns optional client-data cleanup via its destructor, and `VariableAccessed` is declared as the dispatch hook invoked by variable-access sites.

## Dependencies
Relies on standard map, memory, string, and vector headers, with only a forward declaration of `cmMakefile`.

## Integration Points
The header is the bridge between low-level variable-access instrumentation and higher-level consumers such as the `variable_watch()` command. It is general-purpose enough for both diagnostics and programmable callbacks.

## Risks
The callback API is C-style and type-erased through `void*`, which shifts correctness onto consumers. Shared ownership of `Pair` records helps safe mutation but can obscure when cleanup actually occurs.

## Test/Build Signals
This is a foundational utility header with minimal dependencies. Its build signal is broad compile compatibility across components that need watch registration without full makefile definitions.
