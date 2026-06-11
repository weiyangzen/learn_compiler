# Research: sources/bpf-next/arch/alpha/include/asm/elf.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/elf.h`
Purpose: Alpha ELF ABI constants, relocation IDs, core-dump register layout, and auxvec population hooks. Key symbols: `R_ALPHA_*`, `ELF_NGREG`, `elf_check_arch()`, `ELF_PLATFORM`, `ARCH_DLINFO`. Depends on `asm/auxvec.h`, `asm/special_insns.h`, and external dump/cache-shape globals; role is the arch ELF contract for loader, core dump, and user ABI. Risks/study: `ELF_PLATFORM` derives CPU flavor from runtime instructions, and auxvec size must track `ARCH_DLINFO`.
