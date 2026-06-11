# Research: sources/bpf-next/drivers/dma/xilinx/zynqmp_dma.c

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dma/xilinx/zynqmp_dma.c`
Purpose: dmaengine memcpy driver for the ZynqMP/Versal2 DMA controller. It builds paired source/destination linked-list descriptors in coherent memory, manages a single channel, and supports runtime PM.

Important symbols/configuration:
- Register definitions cover IRQ registers, control/data/descriptor attributes, start pointers, byte counters, and controller enable.
- `struct zynqmp_dma_desc_ll` is the low-level descriptor ABI; each software descriptor owns a source LL entry and a destination LL entry.
- `struct zynqmp_dma_desc_sw` tracks simple memcpy request state plus child descriptors chained in `tx_list` when a transfer spans multiple HW descriptors.
- `struct zynqmp_dma_chan` owns descriptor pools/lists, DMA coherency flag, runtime state, burst lengths, and an optional IRQ register offset (`IRQ_REG_OFFSET`) for Versal Gen 2.
- DT/configurable pieces visible here: `xlnx,bus-width`, `dma-coherent`, compatible-specific IRQ offset, clocks `clk_main`/`clk_apb`.

Dependencies/integration:
- Integrates with dmaengine as `DMA_MEMCPY` only.
- Uses runtime PM aggressively: `alloc_chan_resources()` resumes the device, probe enables autosuspend, remove/suspend paths disable clocks.
- Uses `of_dma_controller_register()` but always exposes the single discovered channel through `of_zynqmp_dma_xlate()`.

Risks:
- Only one active channel is modeled; this file does not generalize to multiple child channels.
- Descriptor accounting is manual: `desc_free_cnt` is decremented before allocation and incremented when descriptors are returned; failures after partial allocation could be easy to mishandle.
- `device_terminate_all()` only masks interrupts and frees software-tracked descriptors; it does not explicitly stop hardware beyond that.
- Completion count is inferred from `IRQ_DST_ACCT`, and overflow/account-error paths need the separate overflow handler to clear accounting state.
- PM handling has a subtle fallback path when runtime PM is disabled; both manual and runtime resume/suspend paths must stay consistent.

Study notes:
- The data path is simple: `prep_memcpy()` slices by `ZYNQMP_DMA_MAX_TRANS_LEN`, links LL descriptors, `tx_submit()` links transactions together, `start_transfer()` moves pending to active and programs start pointers.
- The controller expects paired source/destination descriptors, so `desc_size` and coherent pool layout matter for any ABI change.
- `zynqmp_dma_init()` plus `zynqmp_dma_config()` explain controller programming defaults: SG mode, coherent/cache attributes, and burst lengths.
