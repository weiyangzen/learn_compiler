# Research: sources/bpf-next/drivers/watchdog/rzn1_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rzn1_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/N1 where hardware timeout is extremely short and write-once, so Linux relies on watchdog core heartbeats over a fixed hardware period.
- Key symbols/config: only register is `RZN1_WDT_RETRIGGER`; start writes enable/prescale/reset-mode bits plus reload value once; IRQ handler uses `emergency_restart()` on watchdog warning interrupt.
- Risks/study notes: once started, timeout cannot be changed and clock-rate changes after start would skew the interval; driver sets `WATCHDOG_NOWAYOUT_INIT_STATUS` and caps `max_hw_heartbeat_ms` to 1s, making core-assisted keepalive essential.
