# Research: sources/binutils-gdb/gdb/solib.h

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/solib.h`

- Purpose: common data structures and virtual interface for all shared-library backends.
- Important symbols/configuration:
  - `lm_info`: polymorphic base for target-specific link-map metadata.
  - `solib`: shared-library record containing target-supplied identity, resolved host file, loaded `abfd`, objfile, relocated sections, and address range.
  - `solib_ops`: backend interface for relocation, discovery, event handling, symbol-file loading, namespace support, and search ordering.
  - Helper APIs exported to the rest of GDB: `solib_add`, `update_solib_list`, `clear_solib`, `solib_create_inferior_hook`, `handle_solib_event`, `gdb_bfd_scan_elf_dyntag`, etc.
  - Debug macros: `solib_debug_printf`, `SOLIB_SCOPED_DEBUG_START_END`.
- Dependencies:
  - BFD, intrusive-list utilities, section tables, symfile flags, and `program_space`.
- Integration role:
  - Defines the framework that `solib.c`, `solib-svr4.c`, and `solib-target.c` plug into.
  - Gives backends optional extension points for namespaces and core-file/build-id assistance (`find_solib_addr`).
- Risks:
  - `solib` has dual names (`original_name` vs resolved `name`); callers must use the right one for identity vs host-path access.
  - Address range fields are single low/high bounds even though comments note multiple differently relocated segments may exist.
  - Namespace APIs default to assertions if unsupported.
- Study notes:
  - The most important design point is that `current_sos()` returns only target-known runtime facts; host file mapping and symbol loading happen later.
  - `same()` default is filename comparison only, so sophisticated backends must override it, as SVR4 does.
