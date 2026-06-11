# Research: sources/binutils-gdb/gdb/coff-pe-read.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/coff-pe-read.h`
- Purpose: public interface for the PE export-table fallback reader.
- Important symbols: `read_pe_exported_syms` and `pe_text_section_offset`.
- Dependencies: forward-declares `minimal_symbol_reader`, `objfile`, and `bfd`; relies on `CORE_ADDR`.
- Integration role: used by COFF symbol reading to populate minimal symbols from PE exports and to query `.text` offsets when needed.
- Risks: header exposes only high-level entry points; all PE-format assumptions live in the implementation, so callers must treat this as PE-specific, not generic COFF support.
- Study notes: comment documents the fixed default `.text` offset fallback of `0x1000`, which matters when the parser cannot find the real section.
