# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.h

Source group: `group-002411-2aa8a6ad47b0`
Grouped report: `Docs/researches/groups/group-002411-2aa8a6ad47b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.h`

- Purpose: statistics data model and arithmetic macro layer. It defines the persistent port/queue/net stats structs, the stats FSM enums, and the helper macros used to accumulate, diff, extend, and preserve counters across resets.
- Important symbols/configuration: `struct bnx2x_eth_stats` is the main device-wide aggregate; `struct bnx2x_eth_q_stats` is per-queue; `struct bnx2x_eth_q_stats_old` and friends preserve baselines across FW reset/unload; `enum bnx2x_stats_event/state` drive the FSM; macros such as `ADD_64`, `DIFF_64`, `UPDATE_QSTAT`, `UPDATE_FSTAT_QSTAT`, `UPDATE_EXTEND_*` encode most counter math.
- Dependencies: plain type header plus forward declaration of `struct bnx2x`; implementation assumes firmware structs and queue stats layouts provided elsewhere.
- Integration role: this header is the arithmetic contract for `bnx2x_stats.c`. The macros centralize how split hi/lo counters, little-endian firmware fields, and “old snapshot” state are reconciled.
- Risks: macro-heavy code is compact but easy to misuse; many macros depend on local variables with fixed names (`diff`, `qstats`, `old_tclient`, etc.), so refactors must preserve calling context. Counter preservation fields are intentionally asymmetric (“persist over FW reset” vs “persist last value”), which is subtle.
- Study notes: treat the macros as the real logic. Understanding `DIFF_64`, `SUB_64`, `UPDATE_QSTAT`, and `UPDATE_FSTAT_QSTAT` makes the `.c` file much easier to read than following every callsite ad hoc.
