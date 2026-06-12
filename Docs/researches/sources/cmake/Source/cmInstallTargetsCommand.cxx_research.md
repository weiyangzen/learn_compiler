# Research: sources/cmake/Source/cmInstallTargetsCommand.cxx

## Purpose
Implements the legacy `install_targets` command by marking named targets as installable and assigning install/runtime destinations directly on each target object.

## Important APIs/Data Structures
- `cmInstallTargetsCommand(args, status)` is the only API.
- It uses `cmMakefile::cmTargetMap` to look up mutable target entries.
- It updates each target through `SetInstallPath`, `SetRuntimeInstallPath`, and `SetHaveInstallRule`.

## Control Flow
The function first validates there is at least a destination and one target-like argument. It enables the global install target, sets a default runtime directory of `"/bin"`, then walks remaining arguments. A `RUNTIME_DIRECTORY` keyword updates the current runtime destination; every other token is interpreted as a target name and updated in place. At the end, it registers the default install component with the global generator.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmGlobalGenerator`, and `cmTarget`.

## Integration Points
This command mutates target metadata rather than creating a richer install-generator object itself. It relies on the rest of the install pipeline to later consume the target flags it sets.

## Risks
It is a narrow legacy parser with positional semantics and no support for modern install features. A missing target name after `RUNTIME_DIRECTORY` is a hard error, and non-existent targets fail immediately.

## Test/Build Signals
Coverage should validate install-target enabling, runtime directory override parsing, unknown-target errors, and default-component registration.
