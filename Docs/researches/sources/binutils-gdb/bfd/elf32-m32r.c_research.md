# Research: sources/binutils-gdb/bfd/elf32-m32r.c

Source group: `group-000108-e497454ac275`
Grouped report: `Docs/researches/groups/group-000108-e497454ac275_research.md`

## `sources/binutils-gdb/bfd/elf32-m32r.c`

Purpose: BFD ELF backend for M32R/M32RX/M32R2 with full static and dynamic linking support, including REL/RELA compatibility, GOT/PLT generation, small-data (`.sdata`/`.sbss`/`.scommon`) handling around `_SDA_BASE_`, and special HI16/LO16 relocation pairing logic.

Important symbols/configuration:
- `m32r_elf_howto_table[]` is extensive: legacy REL relocs, RELA relocs, GOT/GOTPC/GOTOFF relocs, PLT relocs, dynamic relocs, and GNU vtable relocs all live in one table.
- `m32r_elf_do_10_pcrel_reloc` and `m32r_elf_10_pcrel_reloc` implement the architecture-specific PC-relative rule that branches are relative to `pc & -4`.
- `m32r_elf_generic_reloc` is a local generic-reloc replacement for partial-inplace cases.
- `struct m32r_hi16` and `_m32r_elf_section_data` cache pending HI16 relocations until the matching LO16 relocation arrives.
- `m32r_elf_scom_section`, `_bfd_m32r_elf_symbol_processing`, and `m32r_elf_add_symbol_hook` implement M32R small common data and automatic `.sdata` / `_SDA_BASE_` support.
- Dynamic-link support uses the usual BFD linker hash table plus M32R-specific helpers like `m32r_elf_adjust_dynamic_symbol`, `allocate_dynrelocs`, `m32r_elf_finish_dynamic_symbol`, and `m32r_elf_finish_dynamic_sections`.
- Backend registration is emitted twice: generic M32R targets with tiny `ELF_MAXPAGESIZE 0x1`, then Linux-branded variants with `0x1000`.

Dependencies:
- Strongly tied to BFD ELF infrastructure for dynamic sections, relocation copying, GOT/PLT sizing, GC hooks, and special-section registration.
- Uses `elf/m32r.h` for relocation numbers, ELF flags, and small-common section IDs.
- Depends on ELF section/header helpers and linker callback/reporting paths throughout.

Integration role:
- `m32r_elf_check_relocs` is the first-pass driver: it creates GOT state on demand, marks symbols needing PLT or GOT entries, accumulates dynamic relocation counts, and records vtable metadata for GC.
- `m32r_elf_relocate_section` is the core final-link routine, handling both old REL-style and RELA-style encodings, dynamic-reloc emission for PIC links, GOT/PLT address rewriting, HI16/LO16 pairing, and `_SDA_BASE_`-relative relocation validation.
- `m32r_elf_create_dynamic_sections`, `m32r_elf_late_size_sections`, `m32r_elf_finish_dynamic_symbol`, and `m32r_elf_finish_dynamic_sections` implement ELF shared-library machinery in the standard BFD pattern.
- `m32r_elf_object_p`, `m32r_elf_final_write_processing`, and merge/print flag hooks keep file-level ISA selection synchronized with ELF `e_flags`.

Risks:
- The backend supports both historic REL and newer RELA models in one codepath; the `use_rel` split and mixed addend handling are subtle and easy to regress.
- HI16/LO16 relocation correctness depends on ordered reloc streams and per-section pending-state cleanup; leaked or mismatched state would corrupt addresses.
- Small-data relocation handling is strict: `R_M32R_SDA16*` must target `.sdata`, `.sbss`, or `.scommon`, otherwise linking warns/fails.
- The dynamic relocation path has many symbol-state predicates (`forced_local`, `symbolic`, `def_regular`, `dynindx`, PIC/non-PIC); behavior changes can be nonlocal.
- `m32r_elf_sda16_reloc` for the old-style reloc path still aborts if called directly, signaling an incomplete or intentionally unreachable path.

Study notes:
- This file is best read in layers: relocation primitives, small-data model, dynamic-link machinery, then backend registration.
- The HI16/LO16 deferred-relocation list and `_SDA_BASE_` handling are the main architecture-specific mechanisms beyond ordinary GOT/PLT support.
- Comparing `m32r_elf_relocate_section` with the LM32 backend is useful: both follow generic BFD ELF linker structure, but M32R adds much more legacy-compatibility and small-data logic.
