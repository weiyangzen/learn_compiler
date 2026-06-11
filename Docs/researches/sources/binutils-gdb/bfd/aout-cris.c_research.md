# Research: sources/binutils-gdb/bfd/aout-cris.c

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/aout-cris.c`
- Purpose: CRIS-specific a.out backend layered on the generic `aout32.c`/`aout-target.h` machinery.
- Important configuration: overrides header/layout macros such as `N_TXTOFF`, `N_TXTADDR`, `SEGMENT_SIZE`, `TARGET_PAGE_SIZE`, `ZMAGIC_DISK_BLOCK_SIZE`, and `TARGETNAME`; `SET_ARCH_MACH` forces `bfd_arch_cris` plus `N_MACHTYPE`.
- Important symbols: custom `cris_aout_write_object_contents` sets `RELOC_EXT_SIZE`, CRIS machine type, and header flags; `cris_aout_swap_ext_reloc_out` and `_in` implement CRIS extended relocation serialization; `cris_aout_set_sizes` ensures the backend uses extended reloc records.
- Dependencies/integration: includes `aout32.c` and then `aout-target.h`, so most object parsing/link behavior comes from the generic a.out framework with CRIS overrides injected through macros and function names.
- Risks: relocation handling explicitly supports only relocation types `0..2` (`RELOC_8/16/32`) and flags anything else as wrong format; `N_TXTADDR` is a heuristic derived from entry point alignment, so VMA reconstruction is intentionally approximate without symbols.
- Study notes: this file is a good example of how BFD specializes generic a.out support through macro hooks instead of inheritance-like structs alone.
