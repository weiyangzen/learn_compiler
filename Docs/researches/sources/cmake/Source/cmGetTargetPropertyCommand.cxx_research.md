# Research: sources/cmake/Source/cmGetTargetPropertyCommand.cxx

## Purpose

This file implements `get_target_property()`. It retrieves a target property or alias metadata for a named target and stores the result in a makefile variable.

## Important APIs And Data Structures

- `cmGetTargetPropertyCommand(args, status)`: command entry point.
- Special-case properties: `ALIASED_TARGET` and `ALIAS_GLOBAL`.
- Uses `cmTarget::GetComputedProperty` before falling back to raw `GetProperty`.

## Control Flow

The command requires exactly three arguments: output variable, target name, and property name. It resolves the target with `FindTargetToUse`, failing with a fatal error message if the target does not exist.

For alias-related properties, it first checks whether the requested name is actually an alias. `ALIASED_TARGET` then returns the real target name, while `ALIAS_GLOBAL` reports whether the alias is globally visible. For ordinary properties, it consults computed properties first and then raw target properties. If no value exists, it writes `<var>-NOTFOUND`.

## Dependencies

Direct dependencies are `cmExecutionStatus`, `cmGlobalGenerator`, `cmMakefile`, `cmMessageType`, `cmStringAlgorithms`, `cmTarget`, and `cmValue`.

## Integration Points

- Reads target metadata from the makefile/global-generator target tables.
- Surfaces computed target properties, which can depend on generator-time logic elsewhere in the CMake target model.

## Risks

- Alias handling is special-case behavior; callers expecting raw alias properties rather than translated values may be surprised.
- The command differs from some other getters by producing `<var>-NOTFOUND` instead of plain `NOTFOUND` for missing properties.

## Test/Build Signals

- Important command tests include ordinary properties, computed-property fallbacks, alias queries, nonexistent target errors, and the `<var>-NOTFOUND` miss case.
- Global versus non-global alias visibility is an observable branch.
