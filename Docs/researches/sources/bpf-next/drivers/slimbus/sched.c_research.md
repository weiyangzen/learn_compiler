# Research: sources/bpf-next/drivers/slimbus/sched.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/slimbus/sched.c`
- Purpose: implements SLIMbus clock-pause entry/exit sequencing for controllers.
- Important symbols: `slim_ctrl_clk_pause()` serializes reconfiguration with `sched->m_reconf`, checks pending TID transactions under `ctrl->txn_lock`, sends the three broadcast messages (`BEGIN_RECONFIGURATION`, `NEXT_PAUSE_CLOCK`, `RECONFIGURE_NOW`), and uses `pause_comp` when waking.
- Dependencies/config: depends on `struct slim_controller`, `struct slim_sched`, `slim_do_transfer()`, and controller-provided `wakeup()` when resuming from pause.
- Integration role: framework helper exported to controller/device users; it is the policy layer above transport-specific `xfer_msg`.
- Risks: wake path assumes a prior pause completed and waits a fixed 100 ms; enter-pause rejects only pending response-bearing transactions visible in `tid_idr`, not arbitrary controller-local work.
- Study notes: this file is small but central for understanding how framework-level bus state interacts with controller callbacks and transaction bookkeeping.
