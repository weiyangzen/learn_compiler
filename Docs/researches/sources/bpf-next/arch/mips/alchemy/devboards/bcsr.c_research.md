# Research: sources/bpf-next/arch/mips/alchemy/devboards/bcsr.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/devboards/bcsr.c`
Purpose: abstraction over devboard CPLD/BCSR registers plus a cascaded IRQ controller for CPLD-generated interrupts.

Important symbols/configuration: `bcsr_init()` maps register slots across two physical ranges; exported `bcsr_read()`, `bcsr_write()`, `bcsr_mod()` serialize per-register access; `bcsr_init_irq()` programs CPLD interrupt mask/ack state, assigns `bcsr_irq_type`, and chains a CPLD status register onto a parent IRQ via `bcsr_csc_handler()`.

Dependencies: devboard BCSR register layout from `bcsr.h`, generic Linux IRQ chip/chained IRQ support, and raw MMIO word access.

Integration role: shared utility used by all DB/PB board files for board control bits, LEDs, reset/power, and external interrupt muxing.

Risks: `bcsr_csc_handler()` dispatches only `__ffs(bisr)` and does not loop over multiple pending CPLD sources; no range validation on `enum bcsr_id` API calls.

Study notes: this file is foundational for understanding all devboard-specific code paths.
