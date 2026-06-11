# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.c`
- Register-model implementation for eDMA v0 / HDMA-compatible-unroll modes: programs global/channel registers, builds LL entries in memory or MMIO space, handles legacy viewported vs unrolled register access, services done/abort interrupts, and exposes debugfs/emulated-IRQ hooks.
- Important symbols are the register access macros, `dw_edma_v0_core_handle_int`, `dw_edma_v0_core_start`, `dw_edma_v0_core_ch_config`, and the control-bit encoding for linked-list entries (`CB`, `TCB`, `LLP`, `LIE`, `RIE`, `CCS`, `LLE`).
- Dependencies: `dw-edma-core.h`, `dw-edma-v0-regs.h`, `dw-edma-v0-debugfs.h`, and the map-format field `chip->mf` to choose legacy viewport versus unrolled register access.
- Integration role: plugs into `dw->core` and supplies all hardware actions for v0-class devices, including the interrupt-emulation deassert sequence and doorbell-register offset.
- Risks/study notes: legacy viewport access is serialized with `raw_spinlock_t`, so performance and correctness both depend on not bypassing these helpers; remote-mode LL writes rely on a dummy read for ordering, which is a subtle PCIe visibility assumption.
