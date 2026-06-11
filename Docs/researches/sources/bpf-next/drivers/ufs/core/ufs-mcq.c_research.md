# Research: sources/bpf-next/drivers/ufs/core/ufs-mcq.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-mcq.c`
- Purpose: core implementation for UFS multi-circular-queue operation: queue sizing, memory allocation, register programming, CQ polling/completion, and abort/cleanup support.
- Important symbols: module params `rw_queues`, `read_queues`, `poll_queues`; `ufshcd_mcq_init()` sizes queues and allocates `hba->uhq`; `ufshcd_mcq_make_queues_operational()` programs SQ/CQ register sets; `ufshcd_mcq_poll_cqe_lock()` and `ufshcd_mcq_compl_all_cqes_lock()` drain completions; `ufshcd_mcq_abort()` handles MCQ abort semantics.
- Dependencies: HCI register layout/macros, DMA-coherent memory, block-mq hardware queues, SCSI command/tag mapping, variant ops for resource/runtime config, and quirk bits such as `UFSHCD_QUIRK_MCQ_BROKEN_RTC` / `_BROKEN_INTR`.
- Integration role: this is the main data-path backend when MCQ mode is enabled, bridging blk-mq queue topology to UFS host-controller queue registers and CQE processing.
- Risks: queue-count policy is runtime-tunable via module params and must fit hardware capabilities; some cleanup paths intentionally operate with the controller disabled; abort logic depends on SQ stop/start and can fall back poorly on broken RTC hardware; CQ tag derivation differs between UFSHCI 4.0 and 4.1+.
