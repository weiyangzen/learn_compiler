# Research: sources/binutils-gdb/include/mach-o/external.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/external.h`
- Purpose: canonical on-disk Mach-O structure declarations for BFD, using byte-array fields to avoid host layout/endian issues.
- Important symbols/config: defines external layouts and explicit sizes for headers, sections, segment commands, relocs, symbol tables, dylib metadata, dyld info, fat binaries, dyld cache headers, and many load-command payloads. Also defines relocation bit masks/shifts for LE/BE and scattered relocations.
- Dependencies/integration: central schema header for Mach-O parsing/writing; intended to be combined with constants from `loader.h`, CPU relocation headers, and format-specific decode helpers that convert byte arrays into host integers.
- Risks: size macros must stay aligned with actual struct byte counts; many fields are raw bytes, so every consumer must decode widths/endian correctly; relocation bitfield definitions are target-endian-sensitive for non-scattered relocs.
- Study notes: this is the best entry point for understanding BFD’s Mach-O wire model. Focus first on `mach_o_header_external`, section/segment commands, relocation encoding, and `nlist` layouts.
