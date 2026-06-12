# Research: sources/cmake/Tests/ModuleDefinition/example_dll_2.def

## Purpose
Lists exported symbols for a Windows module-definition test so the linker and CMake's DEF-file handling can be validated.

## Important APIs/Data Structures
- Export list entries: `example_dll_2_function`

## Control Flow
- There is no runtime control flow here; the linker consumes the declarations to decide symbol visibility and ordinal mapping.

## Dependencies
- Consumed by a Windows linker invocation driven from nearby CMake targets, typically alongside matching C sources implementing the exported symbols.

## Integration Points
- Integrates at link time when a target's `MODULE_DEF` or source list includes this file, affecting produced DLL/EXE export tables.

## Risks
- Mismatch between listed exports and actual object symbols will surface as link failures or incorrect module interfaces on Windows-only test paths.

## Test/Build Signals
- Build success depends on the linker accepting the definition file and resolving every declared export against compiled objects.
