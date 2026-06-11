# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.c

Source group: `group-002411-2aa8a6ad47b0`
Grouped report: `Docs/researches/groups/group-002411-2aa8a6ad47b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_stats.c`

- Purpose: statistics collection engine for PF and VF modes. It builds firmware stats queries, drives DMAE copies of hardware counters, merges storm/per-queue/per-port stats into driver-visible totals, and exposes a small state machine for start/update/stop.
- Important symbols/configuration: `bnx2x_storm_stats_post()` sends the FW stats ramrod and explicitly calls `bnx2x_iov_adjust_stats_req()` to append VF queue queries; `bnx2x_hw_stats_post()` and `bnx2x_stats_comp()` manage DMAE completion; `bnx2x_stats_handle()` runs the `STATS_STATE_* x STATS_EVENT_*` state machine; `bnx2x_stats_safe_exec()` serializes callers that must avoid concurrent stats DMA/ramrods.
- Dependencies: includes `bnx2x_stats.h` for data structures/macros, `bnx2x_cmn.h` for driver helpers, and `bnx2x_sriov.h` for SR-IOV query augmentation. Uses shared memory (`SHMEM/SHMEM2`), DMAE command programming, port/MAC/NIG register blocks, and per-queue firmware stats buffers.
- Integration role: statistics is a cross-cutting subsystem. PF mode combines hardware and firmware counters; VF mode skips HW DMAE and only consumes storm stats. SR-IOV hooks matter in two places: adding VF queue queries to PF stats ramrods, and `bnx2x_stats_safe_exec()` being used by VF close/release paths to avoid stats touching soon-to-be-freed VF buffers.
- Risks: correctness depends on strict serialization of stats ramrods and matching storm counters; if firmware stops advancing counters, PF side escalates to `bnx2x_panic()` after repeated misses. The code mixes cumulative counters, saved-old snapshots, and hardware clear-on-read behavior, so reset/recovery paths are delicate.
- Study notes: start with `bnx2x_prep_fw_stats_req()`, then `bnx2x_stats_start()/bnx2x_stats_update()`, then the specific translators (`bnx2x_bmac_stats_update()`, `bnx2x_mstat_stats_update()`, `bnx2x_storm_stats_update()`). The visible SR-IOV-relevant detail is that PF stats ramrods are dynamically widened for active VFs.
