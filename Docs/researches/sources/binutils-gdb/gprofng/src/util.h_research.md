# Research: sources/binutils-gdb/gprofng/src/util.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/util.h`
- Purpose: public utility declarations, inline helpers, portability shims, and common macros.
- Important symbols/config: inline `max/min/streq`, basename/string helpers, time conversions, `dbe_stat_t` musl/non-musl typedefs, exported utility prototypes, `SWAP_ENDIAN`, `ARR_SIZE`.
- Dependencies: `libiberty.h`, `gp-defs.h`, `gp-time.h`, `i18n.h`, `debug.h`, system headers.
- Integration role: common include for both C and C++ parts of the codebase, exposing formatting, path, FS, checksum, and timing helpers with C linkage where needed.
- Risks: inline names like `max`/`min` are generic and can collide; C/C++ boundary is mixed carefully but still broad.
- Study notes: `catch_out_of_memory()` is only declared here in C++ mode; its implementation is outside the provided subset.
