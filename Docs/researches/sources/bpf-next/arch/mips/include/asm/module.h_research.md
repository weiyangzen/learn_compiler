# Research: sources/bpf-next/arch/mips/include/asm/module.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/module.h`
Purpose: MIPS-specific module-loader ABI types and per-module arch state.

Important symbols/configuration:
- `struct mod_arch_specific` tracks DBE exception tables and a `r_mips_hi16_list` relocation chain.
- Defines 64-bit MIPS-specific relocation record layouts `Elf64_Mips_Rel` / `Elf64_Mips_Rela`.
- `CONFIG_32BIT` and `CONFIG_64BIT` select the ELF typedef aliases and relocation extractors `ELF_MIPS_R_SYM()` / `ELF_MIPS_R_TYPE()`.

Dependencies:
- Uses generic ELF types from `<linux/elf.h>`, list primitives, and MIPS exception-table definitions.

Integration role:
- Consumed by the module loader and relocation code to interpret MIPS relocation records and register per-module DBE tables.

Risks:
- ABI layout must exactly match MIPS ELF expectations; mistakes here break module loading at relocation time.
- `struct mips_hi16` is referenced but not defined here, so understanding relocation fixups requires the corresponding loader code.

Study notes:
- The main distinction from generic module headers is MIPS ELF relocation encoding and DBE table support.
