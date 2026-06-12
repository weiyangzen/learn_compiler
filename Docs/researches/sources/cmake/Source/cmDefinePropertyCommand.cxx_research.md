# Research: sources/cmake/Source/cmDefinePropertyCommand.cxx

## Purpose
Implements the `define_property()` command. It parses the command arguments, validates scope and initialization rules, and records the property metadata in `cmState`.

## Important APIs/Data Structures
- Entry point: `cmDefinePropertyCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Uses `cmProperty::ScopeType` to map textual scopes like `GLOBAL`, `TARGET`, and `VARIABLE`.
- Uses `cmArgumentParser` bindings for `PROPERTY`, `BRIEF_DOCS`, `FULL_DOCS`, `INHERITED`, and `INITIALIZE_FROM_VARIABLE`.
- Final side effect: `status.GetMakefile().GetState()->DefineProperty(...)`.

## Control Flow
The function first validates the scope token, then parses keyword arguments from the remaining range. It rejects unknown keywords, missing property names, invalid `INITIALIZE_FROM_VARIABLE` scope usage, suffix mismatches, missing underscores, and reserved variable prefixes before defining the property.

## Dependencies
Depends on argument parsing helpers, `cmExecutionStatus`, `cmMakefile`, `cmState`, `cmProperty`, and string helpers such as `cmHasSuffix`, `cmHasPrefix`, and `cmJoin`.

## Integration Points
This command mutates the global CMake state model by registering property documentation and inheritance behavior. The validation around `INITIALIZE_FROM_VARIABLE` ties the command to target-property initialization semantics used elsewhere in target creation.

## Risks
Most behavior is front-loaded validation, so errors here directly shape user-facing diagnostics. The reserved-prefix and suffix checks are strict; any future expansion of supported naming schemes must stay synchronized with this implementation.

## Test/Build Signals
The file has many argument-validation branches and clear error strings, so command-level tests are the primary signal. It also depends on parser behavior for non-empty docs fields and keyword ordering.
