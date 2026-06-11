# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.h`
- Purpose: defines CLDMA HIF software data structures, ring/descriptor formats, queue/controller objects, buffer sizes, and exported lifecycle/send helpers.
- Important symbols/configuration: buffer sizes `CLDMA_JUMBO_BUFF_SZ`, `CLDMA_SHARED_Q_BUFF_SZ`, `CLDMA_DEDICATED_Q_BUFF_SZ`; `struct cldma_gpd`, `struct cldma_request`, `struct cldma_ring`, `struct cldma_queue`, `struct cldma_ctrl`; `enum cldma_id` and `enum cldma_cfg`.
- Dependencies/integration: consumed by the CLDMA HIF implementation and other T7xx modules that hold `struct cldma_ctrl *`.
- Risks/study notes: `CLDMA_Q_IDX_DUMP` plus dedicated/shared queue config hints at a special dump/exception path; `GPD_FLAGS_HWO` and `GPD_FLAGS_IOC` are key descriptor ownership bits.
