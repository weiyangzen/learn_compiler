# Research: sources/bpf-next/drivers/rtc/rtc-snvs.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-snvs.c`
- Purpose/integration: Freescale/NXP SNVS low-power RTC driver using a regmap/syscon-backed secure counter plus alarm/wakeup support.
- Key symbols/deps: `rtc_read_lp_counter()` stabilizes 64-bit counter reads and converts 47-bit ticks to seconds, `rtc_write_sync_lp()` waits for low-power domain synchronization, `snvs_rtc_enable()` toggles `SRTC_ENV`; depends on regmap, syscon phandle fallback MMIO, clocks, wake IRQ support, RTC core.
- Risks/study notes: clock enable/disable balancing is spread across normal ops, IRQ handling, probe, and noirq PM hooks; `snvs_rtc_set_time()` returns early on disable failure without disabling the clock, so error-path resource symmetry deserves scrutiny.
