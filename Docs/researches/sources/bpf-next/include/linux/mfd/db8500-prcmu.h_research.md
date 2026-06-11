# Research: sources/bpf-next/include/linux/mfd/db8500-prcmu.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/db8500-prcmu.h`
Purpose: firmware-facing API and constant definitions for the DB8500 PRCMU power/reset/clock-management unit, including power-state enums, firmware mailbox status values, watchdog/ABB/clock helpers, and conditional stubs when the MFD driver is absent. Important symbols: large enum set for ROM-code handshakes, AP power states/transitions, DVFS and accelerator states, `struct prcmu_auto_pm_config`, and public APIs such as `db8500_prcmu_set_power_state()`, `prcmu_abb_read/write()`, and raw register accessors. Dependencies/integration: uses `interrupt.h` and `bitops.h`; this is the low-level SoC-specific backend included by the more generic `dbx500-prcmu.h`. Risks/study notes: many enums are firmware protocol values, so changing names without preserving numeric constants would be ABI-breaking. The `#else` stubs return success/default OPPs in many cases, which simplifies callers but can hide missing-platform support if not checked carefully.
