# Research: sources/bpf-next/arch/mips/include/asm/elf.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/elf.h`
- Purpose: core MIPS ELF ABI policy header covering flags/relocations, arch checks, core-dump register formats, personality setup, HWCAP/platform strings, and FP/NaN ELF validation hooks.
- Important symbols/config: large constant set for MIPS ELF extensions; `mips_elf_abiflags_v0`; `elf32_check_arch`/`elf64_check_arch`; `SET_PERSONALITY2`; `ELF_HWCAP`, `ELF_PLATFORM`, `ARCH_DLINFO`; `arch_elf_state` and FP/NAN policy interfaces under `CONFIG_MIPS_FP_SUPPORT`.
- Dependencies/integration/risk: ties together loader, compat ABIs (`o32`, `n32`, `n64`), thread flags, vdso auxv, and FP mode selection. High-risk area: ABI/FP compatibility logic is config-sensitive and easy to break, especially O32 FP64, hybrid FP regs, and legacy-vs-2008 NaN acceptance.
