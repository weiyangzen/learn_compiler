# Research: sources/bpf-next/include/linux/elf-fdpic.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/elf-fdpic.h`
FDPIC ELF loader support header for NOMMU/MMU-aware ELF variants. It aliases 32/64-bit UAPI structures based on `ELF_CLASS` and defines `struct elf_fdpic_params`, which carries copied ELF headers, computed load maps, mapped addresses, stack size, and FDPIC placement flags such as `ELF_FDPIC_FLAG_HONOURVADDR` and `ELF_FDPIC_FLAG_CONSTDISP`. Integration is with `binfmt` loaders and, under `CONFIG_MMU`, architecture-specific layout via `elf_fdpic_arch_lay_out_mm()`. Dependencies are the generic ELF type aliases from `linux/elf.h` and the UAPI FDPIC definitions. Risk is loader correctness: the flags encode mapping constraints that directly affect relocation validity and executable behavior.
