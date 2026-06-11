# Research: sources/bpf-next/drivers/rtc/rtc-m48t86.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m48t86.c`
- Purpose: Platform RTC/NVRAM driver for ST M48T86 / DS12887-style indexed-register hardware.
- Important symbols/configuration: separate index/data MMIO registers; binary vs BCD mode determined by register B `M48T86_B_DM`; NVRAM window `M48T86_NVRAM_LEN`; presence check via `m48t86_verify_chip()`.
- Dependencies/integration: platform MMIO resources, RTC core, nvmem subsystem, OF compatible `"st,m48t86"`.
- Risks/study notes: despite file header saying only BCD/24h is supported, read/write paths handle binary mode and 12h correction; probe mutates last two NVRAM bytes to verify chip presence and restores them only on success path.
