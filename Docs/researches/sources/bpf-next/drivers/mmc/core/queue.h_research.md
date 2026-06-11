# Research: sources/bpf-next/drivers/mmc/core/queue.h

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/queue.h`
- Purpose: type definitions and inline helpers for the MMC block-mq layer.
- Important symbols/configuration: enums `mmc_issued`, `mmc_issue_type`, and `mmc_drv_op`; `struct mmc_blk_request` is the embedded command/data bundle; `struct mmc_queue_req` adds SG state and driver-op metadata; `struct mmc_queue` tracks in-flight counts, CQE busy flags, recovery state, work items, and blk-mq tag set; inline helpers convert between `request` and `mmc_queue_req`.
- Dependencies: block layer types, `struct mmc_host/card`, and block-path code in `queue.c`/`block.c`.
- Integration role: shared data model for queue submission, completion, driver-specific ioctls, and recovery.
- Risks: `in_flight[]`/`cqe_busy` correctness relies on external locking discipline; `MMC_ISSUE_*` categorization directly affects timeout/recovery behavior.
- Study notes: `mmc_tot_in_flight()` and `mmc_cqe_qcnt()` are small but important for request lifetime and retune decisions.
