# Research: sources/bpf-next/drivers/mmc/core/block.h

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/block.h`
- Purpose: internal header exposing the block-layer request/recovery entry points used by the MMC queue code.
- Important symbols: declarations for `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_complete()`, `mmc_blk_mq_recovery()`, `mmc_blk_cqe_recovery()`, and `mmc_blk_mq_complete_work()`.
- Dependencies: forward-declares `struct mmc_queue`, `struct request`, `struct work_struct`, and `enum mmc_issued`.
- Integration role: narrow contract between `block.c` and the queue implementation.
- Risks/study notes: behavior is opaque from the header alone; correctness depends on the queue code honoring the block driver’s recovery/completion model.
