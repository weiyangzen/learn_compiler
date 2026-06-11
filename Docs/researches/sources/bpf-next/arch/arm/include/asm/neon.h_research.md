# Research: sources/bpf-next/arch/arm/include/asm/neon.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/neon.h`
Purpose: NEON capability query plus kernel NEON usage API. Key symbols/config: `cpu_has_neon()`, `kernel_neon_begin()`, `kernel_neon_end()`, and the compile-time `BUILD_BUG_ON_MSG` trap when compiling NEON code in the same TU as `kernel_neon_begin()`. Dependencies/integration: tied to `elf_hwcap`/`HWCAP_NEON` and kernel-mode NEON save/restore code elsewhere. Risks/study notes: the compilation-unit separation rule is the main thing to remember; it exists to stop the compiler from moving NEON instructions outside protected regions.
