# Research: sources/binutils-gdb/bfd/elf32-lm32.c

Source group: `group-000108-e497454ac275`
Grouped report: `Docs/researches/groups/group-000108-e497454ac275_research.md`

## `sources/binutils-gdb/bfd/elf32-lm32.c`

Purpose: BFD ELF backend for LISC/LatticeMico32 32-bit targets, with two target variants emitted from the same file: normal `elf32-lm32` and FDPIC `elf32-lm32fdpic`. It defines relocation semantics, linker hash-table extensions, GOT/PLT/dynamic section handling, GP-relative relocation support, and FDPIC-specific `.rofixup` generation.

Important symbols/configuration:
- `struct elf_lm32_link_hash_table` extends the generic ELF link hash with `sfixup32`, `sdynbss`, `srelbss`, and `relocs32`.
- `lm32_elf_howto_table[]` is the central ABI relocation table, including static relocs (`R_LM32_{8,16,32,HI16,LO16,CALL,BRANCH}`), GOT/GOTOFF relocs, dynamic relocs (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`), and GNU vtable metadata relocs.
- `lm32_reloc_map[]`, `lm32_reloc_type_lookup`, `lm32_reloc_name_lookup`, and `lm32_info_to_howto_rela` bridge BFD reloc codes and ELF relocation IDs.
- `DEFAULT_STACK_SIZE`, `ELF_DYNAMIC_INTERPRETER`, `PLT_ENTRY_SIZE`, and the `PLT0_*` constants parameterize backend output. Notably the LM32 PLT opcode constants are all zero/TODO-like placeholders here.
- `IS_FDPIC`, `create_rofixup_section`, `_lm32fdpic_add_rofixup`, `_lm32fdpic_osec_*` implement FDPIC-specific fixup bookkeeping.
- Backend registration is done twice via `elf32-target.h`: first for standard LM32, then redefined for FDPIC with different max page size and extra hooks.

Dependencies:
- Relies heavily on generic BFD/ELF helpers such as `_bfd_final_link_relocate`, `_bfd_elf_create_got_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_elf_adjust_dynamic_copy`, `RELOC_FOR_GLOBAL_SYMBOL`, and ELF linker section bookkeeping in `elf_link_hash_table`.
- Pulls relocation numbers and flag definitions from `elf/lm32.h`.
- FDPIC behavior depends on program-header inspection via `elf_tdata(...)->phdr` and on the alternate target vector `lm32_elf32_fdpic_vec`.

Integration role:
- `lm32_elf_check_relocs` is the first-pass scanner that decides whether GOT or `.rofixup` sections are needed and counts GOT references.
- `lm32_elf_late_size_sections` allocates GOT/PLT/reloc sections and, for FDPIC, precomputes `.rofixup` size by rescanning input relocs.
- `lm32_elf_relocate_section` performs final relocation, including GP-relative fixups, GOT initialization, FDPIC writable-section checks for `R_LM32_32`, and creation of dynamic relocation entries.
- `lm32_elf_finish_dynamic_symbol` / `lm32_elf_finish_dynamic_sections` materialize PLT/GOT contents, `.rela.*` entries, `.dynamic` tags, and final `.rofixup` invariants.
- `lm32_elf_early_size_sections` and `lm32_elf_fdpic_copy_private_bfd_data` add stack-segment handling for FDPIC outputs.

Risks:
- PLT instruction templates are effectively unimplemented (`PLT0_*` constants are zero; per-symbol PLT filling is marked `TODO`), so dynamic call stubs look incomplete in this visible file.
- `_lm32fdpic_add_rofixup` returns `-1` in a `bfd_vma`; callers appear to ignore the sentinel, so exclusion handling is easy to misuse.
- `.rofixup` sizing is derived from a second scan plus weak-symbol deduplication by name; the logic is fragile and guarded by linker-bug assertions in `finish_dynamic_sections`.
- `R_LM32_32` under FDPIC hard-fails for read-only sections, so script/layout changes can surface late warnings/errors.
- GP assignment depends on linker-created `_gp`; missing `_gp` degrades into dangerous relocation behavior.

Study notes:
- Read this file as three layers: relocation descriptors, first-pass sizing/accounting, then final relocation/output emission.
- FDPIC support is the most non-generic part: track `.rofixup`, GOT writes, and segment writability checks together.
- The duplicated `elf32-target.h` inclusion is the key pattern for understanding how one source defines both standard and FDPIC target vectors.
