# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_tmf.c

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_tmf.c`
- Purpose: implements task management and nexus-clear flows for aic94xx, including internal timer-backed command posting, abort-task, clear-nexus, LU reset, abort/clear task set, and query task.
- Important symbols: `asd_enqueue_internal()`, `asd_clear_nexus_*()` family, `asd_abort_task()`, `asd_initiate_ssp_tmf()`, `asd_query_task()`, and the local `tasklet_completion_status` structure used to shuttle completion state across synchronous waits.
- Dependencies: same ASCB/SCB infrastructure as task submission, Linux timers/completions, SAS TMF response codes, local PHY reset support via `sas_phy_reset()`, and done-list opcode decoding.
- Integration role: error-recovery/control plane for outstanding I/O. It synchronously waits for internal management SCBs and coordinates with normal task completion using shared `task_state_flags` and `completion` pointers inside active ASCBs.
- Risks: concurrency is subtle because TMF code races normal completion, timer expiry, and cleanup; several paths reuse `task->lldd_task` state after waits; many decisions hinge on done-list opcodes rather than richer context; synchronous waits can fail into partially suspended nexus states.
- Study notes: `asd_abort_task()` is the most important function to read carefully. It first tries an SSP ABORT TASK TMF, then may fall back to clear-nexus by tag or transaction context, and finally reasons about whether the original task already completed.
