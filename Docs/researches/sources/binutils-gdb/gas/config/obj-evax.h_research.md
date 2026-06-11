# Research: sources/binutils-gdb/gas/config/obj-evax.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-evax.h`
Defines the EVAX object-format contract used by target back ends: `OBJ_EVAX`, `OUTPUT_FLAVOR`, linkage-fixup list type, hook macros wiring GAS core callbacks to EVAX implementations, and EVAX-specific constants for procedure descriptors/linkage entries. Its integration role is mostly compile-time configuration, exposing `alpha_link_section`, `alpha_linkage_fixup_root`, and the shortening/hook entry points while forcing no-op `S_GET_*` accessors and `OBJ_EMIT_LINENO`. Risk is mostly macro-driven behavior: small changes here alter assembler-wide object-format dispatch, so this file should be read together with `obj-evax.c` and any Alpha target code that populates `enbsym` / linkage metadata.
