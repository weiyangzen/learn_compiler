# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_queues.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_queues.h`
Shared queue constants, queue-state structures, register/descriptor helpers, and exported queue API for the Thunder VF driver.

Important symbols/configuration: per-qset maxima (`MAX_*_QUEUES_PER_QS`), interrupt vector layout (`NICVF_INTR_ID_*`), queue lengths/thresholds (`SND_QUEUE_LEN`, `CMP_QUEUE_LEN`, `RCV_BUF_COUNT`, `CMP_QUEUE_PIPELINE_RSVD`), hardware error enums, and core structs `rbdr`, `rcv_queue`, `cmp_queue`, `snd_queue`, `queue_set`. `nicvf_iova_to_phys()` centralizes IOMMU-aware address translation.

Dependencies/integration: includes `net/xdp.h` and `q_struct.h`, so it bridges Linux XDP state with hardware descriptor formats. The declarations here are consumed by both `nicvf_main.c` and `nicvf_queues.c`.

Risks: many limits are encoded as compile-time constants, so queue-count logic elsewhere assumes these exact capacities; structure layout and cacheline annotations matter for performance and for code that casts descriptor memory.

Study notes: this header is the map for the whole VF datapath. Read it before the `.c` files to understand queue counts, ring sizes, interrupt numbering, and which stats/errors the implementation tracks.
