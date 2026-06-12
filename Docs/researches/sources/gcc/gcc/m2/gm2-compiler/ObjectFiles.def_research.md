# Research: sources/gcc/gcc/m2/gm2-compiler/ObjectFiles.def

## Purpose
`ObjectFiles` tracks object files that have already been seen, using physical filesystem identity rather than just textual names. It prevents duplicate registration of equivalent objects.

## Important APIs/data structures
The abstract container type is `FileObjects`. The lifecycle API is `InitFileObject` and `KillFileObject`, while the operational API is `RegisterModuleObject` and `IsRegistered`. Paths are carried as `DynamicStrings.String`.

## Control flow
A client creates a container, checks or registers object-file locations as modules are discovered, and destroys the container when the owning build/scan phase ends. `RegisterModuleObject` returning `TRUE` only for new objects makes it suitable as a combined membership-and-insert operation.

## Dependencies
The only explicit dependency is `DynamicStrings.String`. The comments reveal hidden dependence on filesystem metadata such as inode identity.

## Integration points
This module fits naturally into module discovery, linker/scaffold assembly, and any phase that must deduplicate object files before composing a final program or library.

## Risks
Physical-identity logic is more correct than string comparison, but it introduces platform and filesystem subtleties. Callers must also manage the lifetime of the `FileObjects` container explicitly.

## Test/build signals
The definition highlights the two key behaviors to validate: registering a new object succeeds once, and later queries recognize the same physical file even if referenced via different path spellings.
