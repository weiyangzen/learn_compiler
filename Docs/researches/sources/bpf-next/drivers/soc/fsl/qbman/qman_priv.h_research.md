# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_priv.h

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_priv.h`
- Internal QMan private header tying the implementation together: declares query result structs, congestion-group bitset helpers, portal configuration struct, revision constants, allocator globals, and internal function prototypes/macros shared across the QMan `.c` files.
- Important definitions are `struct qm_mcr_querywq`, `struct qm_mcr_querycongestion`, `struct qm_mcr_querycgr`, `struct qman_cgrs`, `struct qm_portal_config`, revision macros (`QMAN_REV*`), SDQCR/VDQCR bit encodings, and exported internal globals like `affine_portals` and `qman_dma_portal`.
- Dependencies are `dpaa_sys.h`, public QMan UAPI-ish kernel header `soc/fsl/qman.h`, DMA/IOMMU APIs, and optional PAMU stash support. Integration role is purely internal ABI glue: it defines the structs/macros the C files must agree on exactly.
- Risks/study notes: many helpers encode hardware bit layouts directly, so any mismatch with actual silicon documentation would corrupt portal behavior. `CGR_NUM` is derived from a struct size, which is compact but makes the bitset ABI depend on that underlying packed layout.
