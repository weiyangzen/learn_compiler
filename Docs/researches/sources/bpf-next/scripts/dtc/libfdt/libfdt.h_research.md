# Research: sources/bpf-next/scripts/dtc/libfdt/libfdt.h

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/libfdt.h`
- Purpose: main public libfdt API/ABI header, defining error codes, version constants, inline endian-safe accessors, iteration macros, and function declarations for read-only, write-in-place, sequential-write, and read-write DTB operations.
- Important symbols/configuration: error namespace `FDT_ERR_*`; version constants `FDT_FIRST_SUPPORTED_VERSION`, `FDT_LAST_COMPATIBLE_VERSION`, `FDT_LAST_SUPPORTED_VERSION`; header access macros like `fdt_totalsize()` and setters like `fdt_set_totalsize()`; convenience wrappers/macros for typed property operations.
- Dependencies: includes `libfdt_env.h` for typed endian storage and `fdt.h` for on-disk structures/tags/constants.
- Integration role: stable boundary consumed by dtc tools and any external code manipulating flattened device trees; many `.c` files in `libfdt/` are implementations of declarations here.
- Risks and study notes: many APIs explicitly permit offset-changing mutations, so callers must not cache node/property offsets across mutating calls; `SWIG` guards show the header is also used for language bindings; helper inlines assume exact property sizes for typed setters.
