# Research: sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-core.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-core.c`
- Hardware-ops implementation for HDMA v0, analogous to the eDMA v0 file but with a different register model and explicit support for both linked-list and non-linked-list transfer starts.
- Key functions are `dw_hdma_v0_core_handle_int`, `dw_hdma_v0_core_ll_start`, `dw_hdma_v0_core_non_ll_start`, `dw_hdma_v0_core_ch_config`, and `dw_hdma_v0_core_start` which branches on `chan->non_ll`.
- Dependencies: `dw-edma-core.h`, `dw-hdma-v0-regs.h`, `dw-hdma-v0-debugfs.h`; it is selected when the PCIe layer reports `EDMA_MF_HDMA_NATIVE`.
- Integration role: supplies the `core_ops` backend for HDMA-native hardware, including a simpler per-channel interrupt model than eDMA v0.
- Risks/study notes: non-LL mode is materially different from LL mode and only handles one burst from the current chunk; completion semantics therefore depend on the generic core chunking logic being consistent with that restriction.
