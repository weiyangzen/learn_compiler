# Research: sources/bpf-next/drivers/rtc/rtc-renesas-rtca3.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-renesas-rtca3.c`
- Purpose: platform RTC driver for Renesas RTCA-3 hardware, with time/alarm, periodic-IRQ-assisted alarm programming, automatic error adjustment, runtime PM, and wake support.
- Important symbols/config: `RCR1/RCR2/RSR/RADJ` are central; `struct rtca3_priv` tracks alarm-setup completion state; `rtca3_initial_setup()` configures 24h/calendar mode and error-adjustment parameters from the 32 kHz clock.
- Dependencies: MMIO, runtime PM, reset control, clock framework, multiple named IRQs (`alarm`, `period`, `carry`), RTC core.
- Integration role: `probe()` powers up the block, deasserts reset, enables the always-on counter clock, performs hardware initialization, requests IRQs, registers the RTC, and marks the device wake-capable.
- Risks: alarm programming is timing-sensitive and multi-phase: it writes registers, enables periodic IRQs, waits for two `1/64 s` interrupts, then enables `AIE`. Suspend returns `-EBUSY` if this sequence is in flight. Resume contains recovery logic because deep sleep can lose visible `AF` state.
- Study notes: offset support is unusually sophisticated, mapping ppb requests onto hardware “cycles per 10s/60s” adjustment modes. The explicit “three empty reads after writes” and “wait 6 clock cycles” rules come straight from hardware timing requirements.
