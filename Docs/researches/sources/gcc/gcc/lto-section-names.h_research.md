# Research: sources/gcc/gcc/lto-section-names.h

## Purpose
`lto-section-names.h` centralizes the object-format-dependent string constants used to name GCC's LTO and offload sections. It provides the compile-time contract that section readers, writers, and object-file glue code use to agree on section naming.

## Important APIs/Data Structures
- `LTO_SECTION_NAME_PREFIX`: default section prefix for normal LTO payloads.
- `OFFLOAD_SECTION_NAME_PREFIX`: alternate prefix for offload LTO payloads, with Mach-O-specific spelling.
- `extern const char *section_name_prefix;`: runtime-selected prefix that can point at either normal or offload naming.
- `LTO_SEGMENT_NAME`: Mach-O segment name for LTO sections.
- `OFFLOAD_VAR_TABLE_SECTION_NAME`, `OFFLOAD_FUNC_TABLE_SECTION_NAME`, `OFFLOAD_IND_FUNC_TABLE_SECTION_NAME`: concrete section names for offload symbol tables, specialized by object format.

## Control Flow
There is no runtime algorithm here beyond the external `section_name_prefix` variable that other code sets before generating names. The rest of the file is compile-time preprocessing: Mach-O builds get dual-component section names and a segment constant, while other object formats use ELF-like dotted names.

## Dependencies
- Depends on the `OBJECT_FORMAT_MACHO` configuration macro to choose the correct spelling.
- Used by section-name construction logic elsewhere in the LTO subsystem.

## Integration Points
- Writer-side code uses these macros when creating section names.
- Reader-side or offload support code depends on the exact same strings to locate serialized data in object files.
- The external `section_name_prefix` lets one code path serve both normal LTO and offload-LTO emission.

## Risks
- These names are effectively ABI between GCC components and object files. Any change must be coordinated across readers, writers, and possibly external tooling.
- Object-format conditionals mean platform-specific regressions are possible even from small textual edits.

## Test/Build Signals
- Build-time signal is whether object-format-specific users compile with the expected macros.
- Runtime signal is simple but high impact: if names are wrong, LTO sections become undiscoverable and higher-level readers fail to find required data.
