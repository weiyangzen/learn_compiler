# Research: sources/bpf-next/drivers/rtc/rtc-tegra.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-tegra.c`
- Purpose/integration: Tegra internal RTC driver with shadowed time reads, single alarm channel use, and suspend-time wake configuration.
- Key symbols/deps: `tegra_rtc_wait_while_busy()` aligns writes around the periodic AHB copy window, `tegra_rtc_read_time()` reads milliseconds first to latch shadow seconds, `tegra_rtc_irq_handler()` clears mask/status and reports alarm or periodic events; depends on MMIO, optional DT clock, IRQ, PM sleep.
- Risks/study notes: comments describe tight hardware timing assumptions, but the first loop in `tegra_rtc_wait_while_busy()` appears inverted relative to the surrounding explanation, so that helper merits close validation; suspend directly rewrites interrupt mask/status to leave only wake-capable alarm0.
