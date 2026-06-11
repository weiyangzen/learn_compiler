# Research: sources/binutils-gdb/bfd/stabs.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/stabs.c`
- Purpose: linker-side support for STABS debug info stored in `.stab`/`.stabstr` sections on COFF/ELF-style objects. It merges string tables, removes duplicate include blocks, discards dead entries, rewrites final sections, and maps old offsets to new ones.
- Important symbols: `STABSIZE`/`STRDXOFF`/... define the on-disk 12-byte STABS record layout; `struct stab_section_info` tracks per-section exclusion decisions, string indices, and skip maps; `struct stab_excl_list` records `N_BINCL` entries later rewritten as `N_EXCL`; `_bfd_link_section_stabs`, `_bfd_discard_section_stabs`, `_bfd_write_section_stabs`, `_bfd_write_stab_strings`, `_bfd_stab_section_offset` are the core phases.
- Dependencies: uses BFD allocators/string tables/hash tables, section flags, endian-aware `bfd_get_32`/`bfd_put_32`, and STABS constants from `aout/stab_gnu.h`. The include de-dup hash is keyed by header filename and validated by aggregate character sums plus full buffered symbol text.
- Integration role: called during linker symbol-add, discard, and final write passes. It shrinks `.stab`, suppresses input `.stabstr` sections, populates one linker-created output `.stabstr`, and provides relocation/offset fixups for consumers that still refer to original STABS offsets.
- Risks: logic is hardwired to 32-bit STABS fields despite the explicit FIXME for 64-bit formats; duplicate-header detection depends on string normalization rules that skip file numbers after `(`; malformed string indexes and unusual relocation patterns abort optimization; `stridxs` uses `-1` as a tombstone in an unsigned-sized field, so callers must preserve that convention.
- Study notes: follow the lifecycle of `stridxs` and `cumulative_skips`; understand that section `rawsize` preserves original record count after `size` shrinks; the type-0 STABS entry is treated specially as per-compilation-unit string-table metadata.
