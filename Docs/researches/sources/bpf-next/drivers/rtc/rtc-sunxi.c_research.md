# Research: sources/bpf-next/drivers/rtc/rtc-sunxi.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sunxi.c`
- Purpose/integration: older Allwinner A10/A20 RTC driver with relative-countdown alarm programming and SoC-specific year field width/leap-bit layout.
- Key symbols/deps: `sunxi_rtc_data_year` compatibility data defines min/max year, mask, and leap-bit position; `sunxi_rtc_setalarm()` converts absolute target time to day/hour/min/sec delta encoded in `SUNXI_ALRM_DHMS`; depends on MMIO, IRQ, OF, RTC core.
- Risks/study notes: supported year range is hardware-limited and enforced explicitly; alarm programming only supports up to 255 days ahead and relies on current date registers for readback context.
