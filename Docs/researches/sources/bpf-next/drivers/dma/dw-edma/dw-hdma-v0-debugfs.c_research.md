# Research: sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-debugfs.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-debugfs.c`
- Debugfs implementation for HDMA v0, exposing per-channel write/read register files without the legacy viewport complexity of eDMA v0.
- Key helpers are `dw_hdma_debugfs_u32_get`, `dw_hdma_debugfs_regs_ch`, and the directory builders for write/read channel trees.
- Dependencies: debugfs, `dw-hdma-v0-regs.h`, `dw-edma-core.h`.
- Risk/study note: this instrumentation is straightforward, but because HDMA debugfs is channel-only, it omits any global register visibility that might matter when debugging IRQ routing or global enable state.
