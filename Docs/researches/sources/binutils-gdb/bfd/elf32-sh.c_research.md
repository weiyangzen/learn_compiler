# Research: sources/binutils-gdb/bfd/elf32-sh.c

Source group: `group-000117-3dcbcfdd69d6`
Grouped report: `Docs/researches/groups/group-000117-3dcbcfdd69d6_research.md`

## `sources/binutils-gdb/bfd/elf32-sh.c`
- Purpose: full 32-bit SuperH ELF backend for BFD. This file owns SH relocation semantics, linker relaxation, GOT/PLT/function-descriptor layout, TLS lowering, dynamic section sizing/finalization, core target registration, and SH-specific `e_flags`/architecture merging.
- Important symbols/config:
  - Reloc plumbing: `sh_elf_reloc`, `sh_elf_info_to_howto`, `sh_reloc_map`, `get_howto_table`, `sh_elf_relocate_section`.
  - Relaxation pipeline: `sh_elf_relax_section`, `sh_elf_relax_delete_bytes`, `sh_elf_align_loads`, `sh_elf_swap_insns`, `sh_elf_reloc_loop`.
  - PLT/GOT models: `elf_sh_plt_info`, `elf_sh_plts`, `vxworks_sh_plts`, `fdpic_sh_plts`, `fdpic_sh2a_plts`, plus `get_plt_info`, `get_plt_index`, `get_plt_offset`.
  - SH-specific linker state: `elf_sh_link_hash_entry`, `sh_elf_obj_tdata`, `elf_sh_link_hash_table`.
  - Dynamic/TLS helpers: `create_got_section`, `sh_elf_create_dynamic_sections`, `allocate_dynrelocs`, `sh_elf_finish_dynamic_symbol`, `sh_elf_finish_dynamic_sections`, `dtpoff_base`, `tpoff`, `sh_elf_optimized_tls_reloc`.
  - Backend registration is macro-driven at the end via `elf32-target.h`, with Linux/NetBSD/FDPIC/VxWorks variants selected by repeated macro redefinition.
- Dependencies/integration:
  - Heavy reliance on generic BFD/ELF internals: `_bfd_elf_link_read_relocs`, `_bfd_final_link_relocate`, `_bfd_elf_make_dynamic_reloc_section`, symbol/hash-table helpers, section/dynamic tags, VxWorks helpers, DWARF EH helpers.
  - Depends on SH ABI/reloc constants from `elf/sh.h` and instruction knowledge from `../opcodes/sh-opc.h`.
  - Integrates by overriding nearly every relevant ELF backend hook: object recognition, private-data merge, relocation, relaxation, GC marking, dynamic section lifecycle, EH encoding, and target descriptors.
- Notable behavior:
  - Supports multiple ABI/runtime modes in one backend: normal ELF, VxWorks ELF, FDPIC, and SH2A-specific short FDPIC PLTs.
  - FDPIC handling is pervasive: function descriptors, `.got.funcdesc`, `.rela.got.funcdesc`, `.rofixup`, segment-aware reloc checks, and EH encoding differences.
  - TLS relocations are aggressively optimized (`GD->IE`, `GD->LE`, `IE->LE`, `LD->LE`) by pattern-matching instruction sequences and rewriting code bytes in place.
  - Relaxation rewrites code/data/relocs/symbol values directly and may iterate until no more shortening is possible.
- Risks:
  - Very stateful and mutation-heavy; many paths edit section contents, reloc arrays, and symbol tables in place, so subtle ordering/caching bugs are possible.
  - Several routines assume exact relocation ordering or exact machine instruction templates; malformed or unexpected input often hits warnings, hard failures, or `abort()`.
  - `sh_elf_reloc_loop` uses static function-local state to pair loop relocations, making correctness dependent on consecutive processing.
  - Cross-segment FDPIC reloc rules are easy to violate; some cases downgrade to warnings for non-PIC output but still mark `EF_SH_PIC`.
- Study notes:
  - Best reading order: target-selection macros at end -> hash/object data structs -> `check_relocs`/section sizing -> `finish_dynamic_symbol`/`finish_dynamic_sections` -> `relocate_section` -> relaxation/TLS transforms.
  - The code uses low-bit tagging in offsets/refcounts (`got.offset`, local GOT entries, funcdesc offsets) to mark “already initialized”; track that carefully when tracing GOT/funcdesc paths.
