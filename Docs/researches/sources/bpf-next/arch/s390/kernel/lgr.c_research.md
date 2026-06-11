# Research: sources/bpf-next/arch/s390/kernel/lgr.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/lgr.c`
Purpose: detects and logs Linux Guest Relocation-related platform identity changes over time.

Important symbols/configuration: packed `struct lgr_info` stores facility bits plus STSI 1.1.1 / 2.2.2 / 3.2.2 fields; periodic timer interval `30 min`; globals `lgr_info_last`, `lgr_info_cur`, debug buffer `lgr_dbf`.

Dependencies: `stfle`, `stsi`, EBCDIC conversion, s390 debug facility (`debug_register`, `debug_event`), deferrable timers.

Integration role: `lgr_info_log()` is exported and also called from panic/restart/kdump paths in other files to snapshot relocation/virtualization context.

Risks: only first two VM nesting levels are retained (`VM_LEVEL_MAX 2`) even if hardware reports more; updates use `spin_trylock_irqsave`, so some timer-triggered logs may be skipped under contention.

Study notes: this is a diagnostics helper, not control-path logic. Track `lgr_info_get()` and the timer callback.
