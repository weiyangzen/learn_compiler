# Research: sources/bpf-next/drivers/rtc/rtc-sh.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sh.c`
- Purpose/integration: SuperH/RZ/A on-chip RTC platform driver with time, alarm, wakeup, and legacy capability variations.
- Key symbols/deps: `sh_rtc_read_time()` uses carry-flag and subsecond retry logic for coherent snapshots, `sh_rtc_set_time()` handles 2-digit vs 4-digit year capability, `sh_rtc_set_alarm()` supports per-field “don’t care” alarm matching via `AR_ENB`; depends on MMIO, clocks, IRQs, RTC core, optional `asm/rtc.h`.
- Risks/study notes: year handling and register width differ by capability bits, and coherent reads rely on retry loops around hardware carry behavior; `clk_enable/disable` are used without managed prepare in the fast path, reflecting older clock API style.
