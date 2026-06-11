# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-debugfs.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-debugfs.c`
- Debugfs exposure for eDMA v0 registers, including global write/read register groups and per-channel context registers, with special handling for legacy viewported access.
- Important helpers are `dw_edma_debugfs_u32_get`, `dw_edma_debugfs_create_x32`, and the directory builders for global/per-channel register trees.
- Dependencies: debugfs, `dw-edma-v0-regs.h`, `dw-edma-core.h`, and the `dma.dbg_dev_root` published by dmaengine core.
- Risk/study note: this is read-only instrumentation, but it mirrors the same legacy viewport locking constraints as the runtime path; if register definitions drift, debugfs can mislead debugging even when the fast path still works.
