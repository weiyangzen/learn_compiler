# Research: sources/binutils-gdb/gdb/i386-go32-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-go32-tdep.c`
- Purpose: minimal DJGPP/GO32 i386 ABI description.
- Important symbols: `i386_go32_init_abi`, `i386_coff_osabi_sniffer`.
- Dependencies: generic i386 tdep, x86 target description helpers, OSABI sniffing for COFF `coff-go32-exe` / `coff-go32`.
- Integration role: registers a COFF sniffer and `GDB_OSABI_GO32`; configures DOS filesystem semantics, 16-bit unsigned `wchar_t`, no signal trampolines, and an x87-only default target description when no target description is present.
- Risks: explicitly disables SSE expectations; any DJGPP environment exposing richer register sets would need new target descriptions.
- Study notes: this is intentionally thin compared with Unix targets; the main ABI policy is “plain i386 + DOS quirks”.
