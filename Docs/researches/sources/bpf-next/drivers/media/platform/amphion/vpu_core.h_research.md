# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_core.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_core.h`
- Purpose: small exported surface for core register access, DMA helpers, instance lookup, and state updates.
- Important symbols/config: `csr_readl/writel`, `vpu_alloc_dma`, `vpu_free_dma`, `vpu_core_find_instance`, `vpu_core_set_state`.
- Dependencies/integration: used by SoC-specific bringup, RPC backends, message paths, and debug code.
- Risks/study notes: intentionally narrow; most higher-level core logic stays private to `vpu_core.c`.
