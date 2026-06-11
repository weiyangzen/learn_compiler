# Research: sources/bpf-next/arch/arm/include/asm/hwcap.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hwcap.h`
Purpose: exposes ARM ELF hardware capability globals. It includes UAPI hwcap bits and defines `ELF_HWCAP`/`ELF_HWCAP2` aliases to `elf_hwcap`/`elf_hwcap2`. Integration role is connecting kernel feature detection and ELF/user ABI reporting. Risk/study: no policy here, just ABI state exposure.
