# Research: sources/binutils-gdb/bfd/elf32-moxie.c

Source group: `group-000111-08466798e1a5`
Grouped report: `Docs/researches/groups/group-000111-08466798e1a5_research.md`

## `sources/binutils-gdb/bfd/elf32-moxie.c`
Purpose: Minimal 32-bit ELF backend for the Moxie architecture. It provides a small relocation table, final relocation application, and basic linker integration without GOT/PLT/TLS complexity.

Important symbols/configuration:
- `moxie_elf_howto_table` contains only three relocations visible here:
  - `R_MOXIE_NONE`,
  - `R_MOXIE_32` absolute 32-bit,
  - `R_MOXIE_PCREL10` signed 10-bit PC-relative branch-style relocation.
- `moxie_reloc_map` maps a small BFD reloc set (`BFD_RELOC_NONE`, `BFD_RELOC_32`, `BFD_RELOC_MOXIE_10_PCREL`) to ELF relocation numbers.
- `moxie_reloc_type_lookup`, `moxie_reloc_name_lookup`, `moxie_info_to_howto_rela` provide lookup/decoding.
- Backend macros configure:
  - architecture `bfd_arch_moxie`,
  - machine IDs `EM_MOXIE` and `EM_MOXIE_OLD`,
  - both endian target names,
  - RELA-only operation (`elf_backend_rela_normal 1`, `elf_info_to_howto_rel NULL`),
  - section GC enabled.

Dependencies:
- Uses generic ELF/BFD helpers only: `bfd_elf_generic_reloc`, `_bfd_final_link_relocate`, `_bfd_elf_rela_local_sym`, global-symbol relocation macros, and generic warning/error callbacks.
- ABI constants come from `elf/moxie.h`.

Integration role:
- `moxie_elf_relocate_section` is the core linker hook. It resolves local/global symbols, handles discarded-section references, skips work for relocatable links, and otherwise delegates relocation application to `moxie_final_link_relocate`.
- `moxie_final_link_relocate` currently just forwards to `_bfd_final_link_relocate`; the switch exists as the extension point for future custom relocation behavior.
- `moxie_elf_check_relocs` is effectively a stub for first-pass scanning; it walks relocations and canonicalizes global hash entries but does not allocate GOT/PLT state.

Risks:
- The relocation set is intentionally tiny; any newer ABI features would require explicit expansion.
- `moxie_elf_relocate_section` indexes `moxie_elf_howto_table + r_type` directly, so correctness depends on relocation enum density and `moxie_info_to_howto_rela`’s bounds check elsewhere.
- `moxie_elf_check_relocs` currently does almost nothing; if future relocations need multi-pass bookkeeping, this file would need structural growth rather than small edits.

Study notes:
- This is a good “small backend” example in BFD: lookup table, decode hook, relocate-section loop, minimal check-reloсs pass, and target macro registration.
- Compare it with `elf32-microblaze.c` to see how complexity grows once relaxation, GOT/PLT, TLS, or custom dynamic-link behavior are introduced.
