# Research: sources/bpf-next/arch/sparc/include/asm/elf_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/elf_32.h`
Purpose: SPARC32 ELF ABI definitions. Important symbols: relocation constants, HWCAP bits, `elf_gregset_t`, `elf_fpregset_t`, `elf_check_arch()`, `ELF_ARCH/CLASS/DATA`, `ELF_ET_DYN_BASE`, `ELF_HWCAP`. Dependencies: `ptrace.h`, `mbus.h`. Integration role: exec/core-dump/userspace ABI description for 32-bit SPARC. Risks/study notes: HWCAP exposure is fixed macro-based here, not runtime-probed from this header.
