# Research: sources/bpf-next/drivers/fpga/dfl-afu.h

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-afu.h`
- Purpose: shared internal header for AFU MMIO/DMA region management and port-error exports.
- Important symbols: `struct dfl_afu_mmio_region`, `struct dfl_afu_dma_region`, and `struct dfl_afu`; function prototypes for region/DMA helpers and port enable/disable.
- Dependencies/integration: pulls in `dfl.h` and `linux/mm.h`; used across AFU split compilation units.
- Study notes: `dfl_afu` is intentionally small, holding only region bookkeeping and `num_umsgs`; DFL core state stays in `dfl_feature_dev_data`.
- Risks: `in_use` in DMA regions is declared here but manipulated elsewhere, so lifetime correctness depends on external coordination not shown in this subset.
