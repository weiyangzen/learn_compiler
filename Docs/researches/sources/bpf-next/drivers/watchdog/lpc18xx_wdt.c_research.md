# Research: sources/bpf-next/drivers/watchdog/lpc18xx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/lpc18xx_wdt.c`
- Purpose/integration: LPC18xx watchdog driver for hardware that cannot be disabled once enabled, so `.stop()` is emulated by an internal kernel timer that keeps feeding it.
- Key symbols/dependencies: Hardware sequence uses `WDMOD`, `TC`, `TV`, and a strict feed sequence `0xaa/0x55` protected by `spin_lock_irqsave()`; both register and watchdog clocks must be enabled in probe.
- Risks/study notes: Removal warns that hardware may reboot because the watchdog persists and timer-based feeding ends; restart intentionally performs an invalid feed sequence after enabling reset mode to force immediate reset; timeout limits are derived from a 24-bit downcounter plus fixed divide-by-4 prescaler.
