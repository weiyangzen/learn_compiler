# Research: sources/binutils-gdb/gdb/osabi.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/osabi.h`
Purpose: public API for OSABI sniffing and gdbarch OSABI initialization. Important symbols: registration functions, `gdbarch_lookup_osabi`, `has_gdb_osabi_handler`, `gdbarch_init_osabi`, ELF note helper, and `gdbarch_osabi_enum_name`. Dependencies/integration: used by target/architecture modules to register ABI handlers or sniffers. Risks/study notes: this header defines extension points; compatibility depends on stable enum usage from `gdbsupport/osabi.h`.
