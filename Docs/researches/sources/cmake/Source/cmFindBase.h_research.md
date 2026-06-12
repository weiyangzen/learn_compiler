# Research: sources/cmake/Source/cmFindBase.h

## Purpose
`cmFindBase` declares the main shared base class for most concrete `find_*` commands. It extends `cmFindCommon` with variable/cache semantics, search names, validator support, and path-bucket population helpers.

## Important APIs/Data Structures
- Public API: constructor, destructor, `ParseArguments`, and `Validate`.
- Protected helpers include `ExpandPaths`, `NormalizeFindResult`, and `StoreFindResult`.
- Search state includes `VariableDocumentation`, `VariableType`, `VariableName`, `Names`, `NamesPerDir`, `EnvironmentPath`, `Required`, and `ValidatorName`.
- Internal `FindState` captures whether a variable is undefined, found, or not-found before a new search starts.
- `cmFindBaseDebugState` extends the generic debug-state contract with failed/found location tracking.

## Control Flow
The header suggests a common lifecycle for derived commands: parse arguments, decide whether an existing value short-circuits the search, populate search paths, run the command-specific search, then store/normalize the result and emit debug output if enabled.

## Dependencies
It depends on `cmFindCommon`, `cmStateTypes`, forward declarations for `cmExecutionStatus`, and several standard containers/strings.

## Integration Points
Concrete commands such as `cmFindLibraryCommand` and the not-fully-in-scope `cmFindPathCommand` inherit from this type. The debug-state class also integrates with the configure-log system when not bootstrapping.

## Risks
This class centralizes many toggles that derived classes depend on indirectly, so ABI and behavioral stability matter. `NamesPerDirAllowed` is especially important because derived commands opt in explicitly. Validator support also introduces a user-code callback surface into the shared base.

## Test/Build Signals
Tests should verify both the protected state contract seen by derived classes and the externally visible debug/configure-log behavior. Header build sensitivity is moderate because it defines key inheritance surfaces.
