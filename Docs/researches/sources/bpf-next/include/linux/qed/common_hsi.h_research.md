# Research: sources/bpf-next/include/linux/qed/common_hsi.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/common_hsi.h`
Core hardware/firmware HSI header for QLogic/Marvell `qed`: shared constants, BAR/window maps, queue/doorbell geometry, storm/IGU/PXP/QM/CDU definitions, and many wire-format structs used across ETH, iSCSI, FCoE, RDMA, and NVMe/TCP. Key symbols are the DMA/register-pair helpers (`PTR_LO`, `DMA_REGPAIR_LE`, `HILO_*`), firmware/hardware limits (`MAX_NUM_*`, `FW_*_VERSION`), doorbell/IGU enums and structs, parsing flag structs, and protection/timer/task-context structs (`rdif_task_context`, `tdif_task_context`, `timers_context`). Dependencies are kernel integer/endian/bit macros plus consumers in later protocol headers; this file is effectively the ABI spine for protocol-specific headers. Main risks are silent ABI breakage from field reordering, strict dependence on little-endian conversions and bit masks, and duplicated “reserved” bit space that must stay zero; study it first when tracing queue indices, BAR offsets, or any FW-visible struct layout.
