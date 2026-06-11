# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_mfgpt.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_mfgpt.c`
Purpose: clockevent/clocksource support for the CS5536 MFGPT timer.

Important symbols/configuration: exported `disable_mfgpt0_counter()` / `enable_mfgpt0_counter()`; periodic clockevent via `mfgpt_clockevent`; interrupt handler `timer_interrupt()` acks comparator 2 and fires the event handler; `setup_mfgpt0_timer()` wires interrupt routing MSRs and registers the clockevent; `mfgpt_read()` composes a monotonic-ish clocksource from `jiffies * COMPARE + counter`; `init_mfgpt_clocksource()` only registers on UP systems.

Dependencies/integration: depends on CS5536 MMIO/MSRs, Linux clockevents/clocksource, and MIPS time init.

Risks: oneshot mode is intentionally unsupported due to high deviation; clocksource is disabled on SMP because MFGPT “does not scale”; `mfgpt_read()` relies on static `old_count/old_jifs` and spinlocking to smooth underflow races.

Study notes: this file is both hardware timer driver and workaround layer for a timer that overflows every tick.
