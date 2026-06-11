# Research: sources/bpf-next/arch/csky/include/asm/elf.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/elf.h`
- Purpose: top-level C-SKY ELF ABI header.
- Key symbols/config: `ELF_ARCH`, relocation constants `R_CSKY_*`, `ELF_NGREG`, `elf_check_arch()`, `ELF_CLASS`, `ELF_DATA`, `ELF_ET_DYN_BASE`, `ARCH_HAS_SETUP_ADDITIONAL_PAGES`.
- Dependencies/integration: includes ABI-specific register-copy macro from `<abi/elf.h>` and uses `struct user_fp`.
- Risks: relocation numbers and debugger/core-dump settings are externally visible ABI.
- Study notes: combines generic ELF policy with ABI-specific register layout via indirection.
