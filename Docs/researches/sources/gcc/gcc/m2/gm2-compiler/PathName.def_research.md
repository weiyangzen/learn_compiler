# Research: sources/gcc/gcc/m2/gm2-compiler/PathName.def

## Purpose
`PathName.def` defines the interface for a dictionary of named include/search paths. It packages path-list construction, lookup, mutation, and global registration for use by the compiler’s module and include resolution logic.

## Important APIs/Data Structures
- Opaque type: `NamedPath`.
- Lookup API: `FindNamedPathFile`.
- Mutation APIs: `AddInclude`, `Cons`, `ConsList`, `SetNamedPath`.
- Lifecycle APIs: `InitNamedPath`, `KillNamedPath`, `Stash`.
- Access/debug APIs: `GetNamedPath`, `DumpPathName`.
- Imported supporting types: `DynamicStrings.String` and `DynamicPath.PathList`.

## Control Flow
This file is declarative. Its comments imply the main operational flow:
1. Build or extend named-path chains with `InitNamedPath`, `Cons`, `ConsList`, and `AddInclude`.
2. Register the active dictionary with `SetNamedPath`.
3. Resolve a filename through the registered dictionary via `FindNamedPathFile`, which also reports the matched path name.
4. Recycle lists with `KillNamedPath` or detach ownership with `Stash`.

## Dependencies
- `DynamicStrings.String` provides owned string values.
- `DynamicPath.PathList` supplies the underlying directory lists.
- Consumers likely include preprocessing, import lookup, and command-line path configuration modules.

## Integration Points
- Central to module/include search path management.
- The special handling of unnamed paths as a “user path” shows direct integration with user-specified include flags.
- `DumpPathName` suggests use in diagnostics or debug output.

## Risks
- Opaque ownership plus APIs like `Stash` and `KillNamedPath` imply manual lifetime discipline.
- The behavior for unnamed paths is policy-rich and could surprise callers if they assume uniform dictionary semantics.
- Because path matching returns both file path and path name, callers must keep both values consistent.

## Test/Build Signals
- This is a pure definition module with well-commented contracts.
- Good regression signals would be include-path resolution tests, especially around unnamed user paths and list concatenation.
- No standalone build/test hooks are embedded here.
