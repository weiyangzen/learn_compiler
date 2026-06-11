# Research: sources/bpf-next/drivers/dma/mv_xor_v2.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/mv_xor_v2.c`
Marvell XOR v2 `dmaengine` driver for memcpy, XOR/RAID-style ops, and interrupt-only descriptors. It programs a hardware descriptor queue in coherent memory, uses MSI for completion, and finishes work in a tasklet.

- Important symbols/config:
  `struct mv_xor_v2_descriptor` is the 128-byte HW ABI; `desc_ctrl` encodes op mode (`MEMCPY`, `XOR`, `NOP`, etc.), interrupt-on-done, and active source count.
  `struct mv_xor_v2_device` owns MMIO bases, clocks, descriptor rings, pending count, and one exposed DMA channel.
  `MV_XOR_V2_DESC_NUM` is fixed at 1024; thresholds `MV_XOR_V2_DONE_IMSG_THRD` and `MV_XOR_V2_TIMER_THRD` tune interrupt batching.
- Dependencies/integration:
  Uses platform resources, DT match `marvell,xor-v2`, MSI setup, coherent DMA memory, and the generic `dmaengine` cookie/callback helpers.
  Exposes `device_prep_dma_memcpy`, `device_prep_dma_xor`, `device_prep_dma_interrupt`, and `device_issue_pending`.
- Risks:
  Reused software descriptors are not explicitly zeroed before each prep; correctness depends on overwritten fields covering all hardware-relevant state.
  Queue management is simple ring arithmetic with no obvious fullness guard beyond available SW descriptors.
  Suspend/resume only stops/reinitializes the engine; there is no visible preservation of in-flight work.
- Study notes:
  `mv_xor_v2_set_data_buffers()` is the key hardware packing routine: it stores two 48-bit source addresses across three 32-bit words.
  Completion flow is `IRQ -> tasklet -> read done pointer/count -> cookie complete -> callback -> return SW desc to free list`.
