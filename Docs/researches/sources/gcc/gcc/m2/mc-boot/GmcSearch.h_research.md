# Research: sources/gcc/gcc/m2/mc-boot/GmcSearch.h

## Purpose
`GmcSearch.h` declares the search-path and source-file lookup interface used by mc to locate modules on disk.

## Important APIs/Data Structures
- Search-path setup: `mcSearch_initSearchPath` and `mcSearch_prependSearchPath`.
- File lookup: `mcSearch_findSourceFile`, `mcSearch_findSourceDefFile`, and `mcSearch_findSourceModFile`.
- Extension customization: `mcSearch_setDefExtension` and `mcSearch_setModExtension`.
- The interface revolves around `DynamicStrings_String` values and out-parameters for resolved paths.

## Control Flow
This header contains declarations only. Typical use is to initialize the search path early, mutate it from options, then call one of the lookup functions during import or module resolution.

## Dependencies
It includes `GDynamicStrings.h` plus the common generated headers.

## Integration Points
This is the shared contract between CLI configuration and file-resolution logic. Any module that needs source lookup can use the API without knowing the underlying path representation.

## Risks
The out-parameter contract is low level: callers must respect that `fullPath` is overwritten and may become `NULL` on failure. The header also does not document whether path arguments are copied or borrowed, which matters because the implementation mixes both behaviors.

## Test/Build Signals
Build validation comes from linking with `GmcSearch.cc`. Runtime validation should focus on deterministic path ordering and extension fallback behavior.
