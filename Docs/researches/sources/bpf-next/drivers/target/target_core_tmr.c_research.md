# Research: sources/bpf-next/drivers/target/target_core_tmr.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_tmr.c`
- Purpose: implements task management request infrastructure, especially allocation/release of `se_tmr_req`, `ABORT TASK`, and `LUN RESET` / preempt-and-abort draining logic.
- Important symbols/configuration:
  - Lifecycle: `core_tmr_alloc_req()`, `core_tmr_release_req()`.
  - Abort path: `core_tmr_abort_task()`, `__target_check_io_state()`.
  - Reset path: `core_tmr_drain_tmr_list()`, `core_tmr_drain_state_list()`, `core_tmr_lun_reset()`.
  - Filtering for PR preempt-and-abort uses `target_check_cdb_and_preempt()` against registration abort lists.
- Dependencies:
  - Device queue state lists (`dev->queues[i].state_list`), TMR list (`dev->dev_tmr_list`), session command lock, and backend `tmr_notify()` callback.
  - Reservation and ALUA headers are included because reset/preempt interacts with PR state and LUN-wide semantics.
- Integration role: central abort/reset execution used by transport-layer TMR dispatch. It marks commands aborted, optionally sets `CMD_T_TAS`, moves them off active lists, waits for references to drain, and clears SPC-2 reservations on plain LUN reset.
- Risks:
  - Correctness depends on delicate ordering between queue locks, `sess_cmd_lock`, command krefs, and state flags.
  - `LUN RESET` serializes with `lun_reset_mutex`; without that, overlapping resets could miss commands.
  - Behavior differs depending on TAS, caller session, and preempt list membership; protocol-visible abort completion semantics live here.
- Study notes:
  - Read `__target_check_io_state()` first; it is the key state transition gate.
  - Then compare `core_tmr_abort_task()` versus `core_tmr_lun_reset()` to understand single-command abort versus whole-LUN drain behavior.
