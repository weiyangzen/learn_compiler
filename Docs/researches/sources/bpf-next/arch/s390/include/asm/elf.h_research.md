# Research: sources/bpf-next/arch/s390/include/asm/elf.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/elf.h`
Purpose/role: full s390 ELF ABI header: relocation numbers, HWCAP bits, ELF class/data/machine selection, platform strings, auxv setup, and personality/vDSO/ASLR-related constants. It also defines `elf_check_arch()` and `ARCH_DLINFO`.

Dependencies/integration: used by exec, module/loading, core-dump, and userspace ABI setup code. Risks/study notes: this header mixes raw ABI constants with runtime globals like `elf_hwcap`/`elf_platform`, and the HWCAP numbering must remain stable for userspace loaders and IFUNC resolution.
