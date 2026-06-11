# Research: sources/bpf-next/include/linux/hp_sdc.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hp_sdc.h`
- Purpose: API and register definitions for the HP System Device Controller/i8042 variant used with HIL and timers on supported HP hardware.
- Important symbols: IRQ hook registration APIs, transaction struct and queueing helpers, transaction action flags (`HP_SDC_ACT_*`), SDC status/register/bitfield/command constants, HIL data mangling constants, and the main controller state `hp_i8042_sdc`.
- Dependencies/integration: depends on interrupts, timers, timekeeping, architecture hardware headers, and HIL support. It bridges IRQ/tasklet-driven SDC I/O with higher HIL and keyboard/timer consumers.
- Risks: transaction sequencing is specialized and flag-heavy; comments warn about illegal flag combinations. The central controller struct contains multiple lock domains (`ibf_lock`, `lock`, `rtq_lock`, `hook_lock`) plus IRQ/NMI callbacks, so context correctness is crucial.
- Study notes: read the command/register section as a hardware programming reference, then map it to `hp_sdc_transaction` and the queued I/O model in `hp_i8042_sdc`.
