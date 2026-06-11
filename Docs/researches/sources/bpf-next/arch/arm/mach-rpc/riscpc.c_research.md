# Research: sources/bpf-next/arch/arm/mach-rpc/riscpc.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/riscpc.c`
Machine file for Acorn RiscPC: parses ACORN ATAGs, maps VRAM/IO/EASI, registers built-in platform devices (IOMD, keyboard, serial, framebuffer, PATA, RTC board-info), and defines restart behavior. Risks are heavy reliance on legacy ATAG boot data and fixed physical addresses, plus ELF capability masking (`~HWCAP_HALF`) to reflect CPU/MMIO quirks.
