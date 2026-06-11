# Research: sources/binutils-gdb/gdb/coff-pe-read.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/coff-pe-read.c`
- Purpose: fallback PE/COFF export-table reader that creates minimal symbols from DLL exports when richer debug symbols are absent.
- Important symbols: `read_pe_exported_syms` is the main entry point; `read_pe_section_data` tracks RVA ranges, loaded offsets, symbol types, and BFD section indices; `add_pe_exported_sym` records ordinary exports; `add_pe_forwarded_sym` resolves forwarded exports via existing minimal symbols; `pe_text_section_offset` extracts `.text` RVA alignment info; `debug_coff_pe_read` controls diagnostics.
- Dependencies: uses raw BFD I/O, PE/COFF layout knowledge from `coff/internal.h`, minimal-symbol APIs, program-space lookup, and `add_setshow_zuinteger_cmd` for debug command registration.
- Integration role: supplements `coffread.c` on PE binaries, especially stripped DLLs, by producing at least export-level symbol names in GDB’s minimal symbol table.
- Risks: PE parsing is manual and offset-based, with architecture allowlists (`pe-i386`, `pe-x86-64`, aarch64, ARM WinCE); unsupported or slightly variant targets are skipped. Forwarded-symbol resolution depends on already-loaded target DLL symbols and may silently fail except for debug logs. Some generated symbols can point outside the current objfile’s sections by design.
- Study notes: exported names are recorded twice, both bare and `DLL!name`, matching WinDbg-style qualification. Name truncation removes the final file-extension suffix before qualification.
