# Research: sources/bpf-next/arch/sparc/include/asm/elf_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/elf_64.h`
Purpose: SPARC64 ELF and compat ELF ABI definitions. Important symbols: relocation constants including `R_SPARC_UA64`, extensive HWCAP/AV feature bits, 64-bit and compat regset types, `ELF_ET_DYN_BASE`, runtime `ELF_HWCAP = sparc64_elf_hwcap`, `SET_PERSONALITY()`, `ARCH_DLINFO`, `arch_setup_additional_pages()`. Dependencies: processor/ADI state, thread flags, VDSO, binfmt setup. Integration role: central ABI contract for exec, auxvec, core dumps, compat loading, VDSO, and ADI feature advertisement. Risks/study notes: this header directly injects ADI auxvec entries and toggles `TIF_32BIT`, so it is not just passive metadata.
