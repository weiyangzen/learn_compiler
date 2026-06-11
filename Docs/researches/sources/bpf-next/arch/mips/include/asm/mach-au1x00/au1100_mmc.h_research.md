# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1100_mmc.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1100_mmc.h`
Register and platform-data header for the Au1100 MMC/SD controller. It exposes `struct au1xmmc_platform_data` callbacks for card-detect/power/RO handling and LED association, then enumerates base addresses, register offsets, and detailed bitfields for config/status/command blocks. Dependencies include `linux/leds.h`; integration role is a driver-facing hardware contract for the Au1100/Au1x MMC host. Risks/study notes: the bit naming is very raw/datasheet-like, so consumers must apply their own sequencing and error handling carefully.
