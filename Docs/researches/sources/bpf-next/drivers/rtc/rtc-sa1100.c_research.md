# Research: sources/bpf-next/drivers/rtc/rtc-sa1100.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sa1100.c`
- Purpose/integration: platform RTC driver for SA11x0/PXA2xx-style MMIO RTC blocks; wires time/alarm handling into the Linux RTC class and exports `sa1100_rtc_init()` for reuse.
- Key symbols/deps: `sa1100_rtc_interrupt()` clears/acks quirky `RTSR` bits, `sa1100_rtc_probe()` selects register layout by SoC/DT compatibility, `sa1100_rtc_ops` provides time/alarm/proc hooks; depends on `clk`, `platform_device`, MMIO helpers, IRQ APIs, RTC core, OF/PM.
- Risks/study notes: hardware has documented RTSR spurious-pending behavior and nonuniform register offsets; alarm programming rewrites `RTSR` with multiple read-modify-write cycles under spinlock, so this file is mainly about errata containment and correct interrupt acknowledgement.
