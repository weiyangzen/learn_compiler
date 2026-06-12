# Research: sources/cmake/Source/cmFindPathCommand.h

## Purpose
Declares the `cmFindPathCommand` specialization of `cmFindBase` for locating header files or include directories.

## Important APIs/Data Structures
- Public constructors allow the standard `find_path` name or a custom command name.
- `InitialPass` drives command execution.
- Private helpers `FindHeaderInFramework`, `FindHeader`, `FindNormalHeader`, and `FindFrameworkHeader` define the search decomposition.
- `IncludeFileInPath` is the key mode flag controlling whether results point at a directory or the matched file.

## Control Flow
- The header establishes a thin orchestration layer over `cmFindBase`: parse common arguments, choose a framework-aware or normal search helper, then persist the result.
- The free function `cmFindPath(...)` provides the procedural command entry used by command registration.

## Dependencies
- Inherits from `cmFindBase`.
- Uses standard strings/vectors and references `cmExecutionStatus`.

## Integration Points
- Fits into the family of `find_*` commands sharing `cmFindBase` argument parsing and search-path setup.
- The custom command-name constructor allows reuse for related path-finding commands with the same semantics.

## Risks
- The API surface is small, so most risk is inherited from `cmFindBase` state expectations and the `IncludeFileInPath` mode flag.
- Header comments still describe "library" search in places, which can mislead maintainers if copied without checking the implementation.

## Test/Build Signals
- Build coverage should ensure the class remains constructible and the free-function wrapper still matches the registered command signature.
- Behavior tests belong mostly in the implementation path.
