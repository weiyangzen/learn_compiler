# Research: sources/bpf-next/drivers/mmc/host/mmc_hsq.h

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/mmc_hsq.h`
- Purpose: public local header for the MMC software queue facility.
- Important symbols: queue sizing constants (`HSQ_NUM_SLOTS`, `HSQ_NORMAL_DEPTH`, `HSQ_PERFORMANCE_DEPTH`), `struct hsq_slot`, and `struct mmc_hsq` with queue bookkeeping, wait/retry state, and the tag-linked-list array `tag_slot[]`.
- Dependencies: MMC core types and kernel sync primitives via consumers; function prototypes expose init, suspend/resume, and finalize hooks.
- Integration role: host drivers or shared MMC infrastructure include this header to embed `struct mmc_hsq` and wire the software queue into an `mmc_host`.
- Risks/study notes: `HSQ_INVALID_TAG` is encoded as `HSQ_NUM_SLOTS`, so all tag handling assumes valid tags are strictly `< 64`; the layout shows this queue is single in-flight plus queued-followers, not true multi-dispatch hardware CQE.
