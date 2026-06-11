# Research: sources/binutils-gdb/bfd/elf32-ft32.c

Source group: `group-000106-b38f3d432ddc`
Grouped report: `Docs/researches/groups/group-000106-b38f3d432ddc_research.md`

## `sources/binutils-gdb/bfd/elf32-ft32.c`
- Purpose: FT32-specific 32-bit ELF BFD backend. It defines relocation semantics, final-link relocation behavior, and linker relaxation that fuses adjacent FT32 instructions into shorter encodings.
- Important symbols/configuration: `ft32_elf_howto_table` is the core relocation descriptor table; `ft32_reloc_map` maps generic BFD reloc codes to FT32 ELF reloc IDs; backend hooks are wired via `elf_backend_relocate_section`, `bfd_elf32_bfd_relax_section`, and target macros at the end.
- Relocation handling: `ft32_info_to_howto_rela` validates `R_FT32_*` values; `ft32_elf_relocate_section` resolves local/global symbols with standard BFD helpers, then special-cases `R_FT32_SC0`, `R_FT32_SC1`, and `R_FT32_DIFF32` while delegating most work to `_bfd_final_link_relocate`.
- Relaxation flow: `ft32_reloc_shortable` decides whether relocations can become shortcodes; `ft32_elf_relax_section` scans adjacent relocs, fuses them into one 27-bit packed instruction, rewrites reloc kinds to `R_FT32_SC0`/`SC1` or `NONE`, and removes bytes with `elf32_ft32_relax_delete_bytes`.
- Dependencies/integration: relies on generic ELF/BFD machinery plus FT32-specific opcode helpers from `elf/ft32.h` and `opcode/ft32.h` (`ft32_split_shortcode`, `ft32_merge_shortcode`, `ft32_shortcode`).
- Risks: relaxation is intricate and mutates section contents, relocs, local symbols, and global symbols in place; diff reloc maintenance (`R_FT32_DIFF32`) is easy to get wrong when code shrinks; `error_return` in `ft32_elf_relax_section` still returns `true`, which looks like failure masking; one `irel_next->r_info` rewrite uses the first reloc’s symbol field, which is worth auditing.
- Study notes: trace `R_FT32_18` through relaxation, because it is the only reloc converted into `SC0`/`SC1`; the addend-fixup helpers show how this backend preserves reloc semantics after instruction deletion.
