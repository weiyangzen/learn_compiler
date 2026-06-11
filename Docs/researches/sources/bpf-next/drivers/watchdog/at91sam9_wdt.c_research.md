# Research: sources/bpf-next/drivers/watchdog/at91sam9_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/at91sam9_wdt.c`
- Purpose: AT91SAM9 watchdog driver that accommodates one-time-programmable mode register behavior and potentially software-serviced fault interrupts.
- Important symbols/config: conversion macros between watchdog ticks and time, `struct at91wdt` containing a kernel timer and `next_heartbeat`, module params `heartbeat` and `nowayout`, and DT-driven `mr`/`mr_mask` programming.
- Hardware behavior: the hardware watchdog cannot be stopped once configured, so `stop` is a no-op. A kernel timer (`at91_ping`) periodically resets the hardware watchdog more often than userspace’s requested timeout, while userspace activity only updates `next_heartbeat`.
- Dependencies/integration: DT parsing (`atmel,max-heartbeat-sec`, `atmel,min-heartbeat-sec`, `atmel,watchdog-type`, `atmel,reset-type`, halt/disable flags), optional IRQ for software-watchdog mode, enabled slow clock, and watchdog core registration.
- Risks: comments explicitly warn that bootloader writes to the mode register can prevent Linux from changing timeout/configuration. The initialization path tries to rewrite `AT91_WDT_MR` only under narrow conditions (`tmp == WDT_MR_RESET`), so boot firmware state matters a lot. If the timer stops running, the machine will reset.
- Study notes: the driver’s effective model is “kernel pings hardware, userspace pings kernel deadline.” The min/max heartbeat derivation from programmed WDV/WDD fields is central to understanding its timing guarantees.
