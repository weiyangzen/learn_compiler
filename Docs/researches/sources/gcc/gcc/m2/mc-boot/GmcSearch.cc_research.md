# Research: sources/gcc/gcc/m2/mc-boot/GmcSearch.cc

## Purpose
`GmcSearch.cc` manages mc's source-file search paths and default module extensions. It builds the effective lookup path from an initial path plus user-supplied `-I` entries, then searches for source, definition, or implementation modules on disk.

## Important APIs/Data Structures
- Global strings `Def`, `Mod`, `UserPath`, and `InitialPath` hold search configuration.
- Public APIs: `mcSearch_initSearchPath`, `mcSearch_prependSearchPath`, `mcSearch_findSourceFile`, `mcSearch_findSourceDefFile`, `mcSearch_findSourceModFile`, `mcSearch_setDefExtension`, and `mcSearch_setModExtension`.
- The path separator is hardcoded as `':'`; directory joining uses `'/'`.

## Control Flow
`_M2_mcSearch_init` calls `Init`, which seeds `UserPath` to empty and `InitialPath` to `"."`. `prependSearchPath` grows `UserPath`. `findSourceFile` constructs `completeSearchPath`, slices it by colon, turns `"."` into the bare filename, otherwise joins directory and filename, and returns the first path for which `SFIO_Exists` succeeds. The definition/module helpers first try custom extensions if configured, then fall back to `def` or `mod`.

## Dependencies
The module depends on `GDynamicStrings` for path slicing and concatenation, `GSFIO` for existence checks, and `GmcFileName` for combining module stems with extensions.

## Integration Points
Option parsing uses `mcSearch_prependSearchPath` for `-I`. Later compilation phases can ask for a source module by stem rather than rebuilding path logic themselves. The extension setters allow front-end configuration to influence file lookup globally.

## Risks
The implementation is process-global and mutable, so it is not safe for parallel independent compilations in one process. Search semantics are Unix-specific because both separators are hardcoded. `mcSearch_initSearchPath` appears to take ownership of its argument directly rather than duplicating it, so caller lifetime assumptions matter. Path lookup stops at the first match and performs no canonicalization, which can preserve duplicate or relative paths.

## Test/Build Signals
The file is generated and exposes `_M2_mcSearch_init/_fini`. Good verification signals are path-order tests, custom extension tests, `"."` handling, and missing-file cases that must return `false` with `fullPath = NULL`.
