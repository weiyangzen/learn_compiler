# Research: sources/bpf-next/drivers/rtc/rtc-ds1742.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1742.c`
Purpose: simple platform/MMIO RTC driver for DS1742/DS1743 with memory-backed NVRAM. Important symbols: dual-use control/century register layout, `last_jiffies` delay to avoid unstable consecutive reads, `ioaddr_nvram` vs. `ioaddr_rtc`, and resource-sized nvmem registration from probe. Dependencies/integration: platform resources, OF match table, RTC core, nvmem core. Risks/study notes: no alarm/IRQ support; the driver trusts the RTC window to be the last 8 bytes of the memory resource; battery/validity handling is warning-only.
