# Research: sources/bpf-next/drivers/mmc/core/queue.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/queue.c`
- Purpose: block-mq queue implementation for MMC block devices, including CQE/HSQ dispatch, timeout handling, recovery, scatterlist allocation, and queue-limit setup.
- Important symbols/configuration: `mmc_issue_type()` classifies requests into sync/DCMD/async; `mmc_mq_queue_rq()` is the submission hot path; `mmc_cqe_timed_out()` and `mmc_mq_recovery_handler()` handle CQE errors/recovery; `mmc_alloc_disk()` derives `queue_limits` from card/host capabilities; `mmc_init_queue()` sets queue depth (`cmdq_depth` for CQE, otherwise `MMC_QUEUE_DEPTH`); discard support comes from `mmc_queue_setup_discard()`.
- Dependencies: block layer (`blk_mq_*`), MMC block-layer helpers such as `mmc_blk_mq_issue_rq`, `mmc_blk_cqe_recovery`, `mmc_blk_mq_complete`, DMA merge-boundary helpers, host CQE ops, card feature fields from `mmc.c`.
- Integration role: bridge from generic block requests to MMC request execution, enforcing host/card capability limits and coordinating recovery with the core.
- Risks: concurrency is delicate around `mq->busy`, `in_flight[]`, and `recovery_needed`; timeout behavior differs sharply between CQE and non-CQE paths; queue depth must match hardware for CQE tags; request/card reference accounting depends on correct started/not-started transitions.
- Study notes: trace `mmc_init_queue()` setup first, then `mmc_mq_queue_rq()` and `mmc_mq_recovery_handler()` for runtime behavior.
