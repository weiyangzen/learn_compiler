# Research: sources/gcc/include/xtensa-dynconfig.h

## Purpose
This header provides a dynamic alternative to static Xtensa configuration headers. It version-controls configuration structs, declares loaders/accessors, and maps familiar `XCHAL_*`/`XSHAL_*` macros onto fields returned at runtime.

## Important APIs/Data Structures
The versioned payloads are `struct xtensa_config_v1` through `struct xtensa_config_v4`, covering core ISA/cache/MMU/debug/ABI properties, march metadata, newer feature bits, and unaligned-access/data-width properties. Public functions are `xtensa_load_config`, `xtensa_get_config_v1`, `xtensa_get_config_v2`, `xtensa_get_config_v3`, and `xtensa_get_config_v4`.

When `XTENSA_CONFIG_DEFINITION` is set, the header also provides default fallback macro values plus entry-list macros such as `XTENSA_CONFIG_V1_ENTRY_LIST`, `XTENSA_CONFIG_INSTANCE_LIST`, and `XTENSA_CONFIG_ENTRY_LIST`. In normal use, macros like `XCHAL_HAVE_BE` or `XTENSA_MARCH_LATEST` expand to accessor calls on the versioned config structs.

## Control Flow
Runtime control begins with `xtensa_load_config`, which selects a named configuration or defaults depending on caller-supplied fallback definitions. After loading, downstream code reads configuration through macros that dereference the current `xtensa_get_config_vN()` pointers. The versioning comments describe the extension workflow for adding new config generations without breaking older consumers.

## Dependencies
The file is self-contained in declarations but depends on external implementations of the load/accessor functions and on cooperating users to define `xtensa_get_config_vN()` when integrating into gcc/binutils or similar consumers.

## Integration Points
This header is the bridge between Xtensa-capable toolchain code and a runtime-selected core description, allowing one build to support multiple configurations. The entry-list macros also suggest code-generation or serialization use cases for enumerating all config fields systematically.

## Risks
Macro accessors now have runtime dependency and call cost, unlike the static header variant. Callers must ensure configuration is loaded before using feature macros, and version drift must be managed carefully when extending `xtensa_config_vN`. The `XTENSA_CONFIG_DEFINITION` branch introduces dual semantics in one header, which can be fragile if compilation units disagree on how it is included.

## Test/Build Signals
The versioned structs and explicit extension instructions are strong maintenance signals. Tests should cover default fallbacks, config loading by name, consistency between static/default values and loaded values, and correct exposure of newer v2-v4 fields through the macro layer.
