# Research: sources/binutils-gdb/gdb/symfile.h

Source group: `group-000359-152791521c5f`
Grouped report: `Docs/researches/groups/group-000359-152791521c5f_research.md`

## `sources/binutils-gdb/gdb/symfile.h`
- Purpose: public interface for symbol-file loading, relocation, overlay helpers, filename-language mapping, and separate-debuginfo lookup.
- Important symbols/configuration: `other_sections` / `section_addr_info`; `symfile_segment_data`; `sym_probe_fns`; `sym_fns`; declarations for default symbol-reader helpers, symbol-file add/open APIs, overlay utilities, separate-debug macros, and command entry points.
- Dependencies: requires prior inclusion of `bfd.h`; also depends on `symtab.h`, `probe.h`, `symfile-add-flags.h`, `objfile-flags.h`, `gdb_bfd.h`, and `target-section.h`.
- Integration role: defines the reader plugin interface (`sym_fns`) that format-specific loaders must implement and the common services core GDB expects around them.
- Risks: interface is wide and mixes low-level reader hooks with user-command entry points and global state; callers must distinguish `symfile_add_flags` from `objfile_flags`; `other_sections::sectindex` has a documented temporary exception during add-symbol-file processing.
- Study notes: the most important abstraction here is `sym_fns`; understanding those callbacks explains how `symfile.c` delegates actual format parsing.
