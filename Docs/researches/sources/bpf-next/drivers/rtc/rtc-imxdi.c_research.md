# Research: sources/bpf-next/drivers/rtc/rtc-imxdi.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-imxdi.c`
Purpose: complex RTC driver for the i.MX DryIce security/tamper block, including time/alarm, write-completion synchronization, tamper-state recovery, and wake IRQ handling. Important symbols: extensive register/status bit definitions, state handlers `di_handle_*_state()`, interrupt-controlled write helper `di_write_wait()`, `dryice_irq()` plus workqueue-based alarm completion, and tamper reporting helpers. Dependencies/integration: platform MMIO, clocks, RTC core, workqueues, optional second security IRQ, PM wake IRQ APIs, OF matching. Risks/study notes: reading `DSR` has side effects (`WCF` clear), which drives much of the locking complexity; many failure paths require a main or battery power cycle; time/alarm precision is seconds only despite a 47-bit 32 kHz counter.
