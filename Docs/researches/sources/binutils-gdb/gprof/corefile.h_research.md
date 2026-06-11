# Research: sources/binutils-gdb/gprof/corefile.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/corefile.h`
Purpose: public interface for executable/core-image handling and symbol extraction.

Important symbols: `struct function_map`, globals for `symbol_map`, `core_bfd`, `core_text_sect`, `core_text_space`, `offset_to_code`, plus prototypes for symbol-table construction helpers.

Dependencies/integration: exposes state shared across `gprof.c`, `gmon_io.c`, call scanners, and `symtab.c`.

Risks/study notes: this header exports mutable global state rather than opaque handles, so ordering and initialization discipline matter across the whole tool.
