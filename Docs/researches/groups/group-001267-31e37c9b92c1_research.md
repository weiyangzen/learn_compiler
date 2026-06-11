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

## `sources/bpf-next/drivers/dma/mxs-dma.c`
Freescale/NXP MXS APBH/APBX DMA controller driver supporting slave SG, cyclic DMA, and a special “PIO mode” where DMA writes peripheral registers.

- Important symbols/config:
  `struct mxs_dma_ccw` is the hardware command/control word format; `bits`, `xfer_bytes`, `bufaddr`, and `pio_words[]` define each segment.
  `struct mxs_dma_chan` tracks one logical channel, one reusable async descriptor, CCW storage, IRQ, status, and semaphore/cyclic flags.
  `HW_APBHX_CHn_*()` macros abstract per-version/per-controller register layouts.
- Dependencies/integration:
  Uses DT compatibles for i.MX23/i.MX28 APBH/APBX, `of_dma` controller registration, `stmp_reset_block()`, per-channel IRQs, and common `dmaengine` APIs.
  Exposes `device_prep_slave_sg`, `device_prep_dma_cyclic`, pause/resume/terminate, and computes residue for cyclic mode from BAR.
- Risks:
  `device_issue_pending = mxs_dma_enable_chan` means issuing pending directly kicks hardware; there is no separate queued descriptor list.
  `mxs_dma_prep_slave_sg()` multiplexes normal SG and PIO programming via `DMA_TRANS_NONE`; the PIO path treats `sgl` as raw words, which is specialized and easy to misuse.
  Visible probable typo: `dmaenginem_async_device_register()` looks inconsistent with standard `dma_async_device_register()`.
  Reset handling contains controller-specific stalls/workarounds, especially APBX `READ_FLUSH`.
- Study notes:
  Cyclic mode relies on semaphores and IRQ-time semaphore replenishment rather than descriptor rewriting.
  The long comment above `mxs_dma_prep_slave_sg()` explains the expected append/ACK calling convention; that behavior is central to understanding chained submissions.

## `sources/bpf-next/drivers/dma/nbpfaxi.c`
Renesas NBPFAXI64 DMAengine driver with RAM-resident linked descriptors, supporting memcpy and slave SG transfers over DT-selected terminals/request-line modes.

- Important symbols/config:
  `struct nbpf_link_reg` is the packed hardware link descriptor ABI.
  `struct nbpf_desc` is the dmaengine-visible descriptor; it owns a list of `struct nbpf_link_desc` segment wrappers and tracks total length / user ACK state.
  `struct nbpf_channel` maintains free/queued/active/done descriptor lists plus per-channel slave config and IRQ/tasklet state.
  `nbpf_cfg[]` maps compatible strings to channel count and internal buffer size.
- Dependencies/integration:
  Registered as both platform driver and DT DMA controller; `nbpf_of_xlate()` consumes two cells: terminal and request-line flags.
  Exposes `device_prep_dma_memcpy`, `device_prep_slave_sg`, `device_config`, `device_pause`, `device_terminate_all`, and uses shared or per-channel IRQ topologies.
- Risks:
  Descriptor/page allocation is sophisticated and lock-sensitive; `nbpf_desc_get()` deliberately drops/reacquires locks and retries if pools were consumed.
  Error IRQ handling aborts all queued work on the channel with no callbacks.
  Visible bug in `nbpf_desc_page_alloc()` cleanup: `dma_unmap_single(... sizeof(hwdesc) ...)` uses pointer size, not descriptor size.
  Transfer setup heavily depends on width/burst heuristics in `nbpf_prep_one()`; partial/unknown-length receive devices are explicitly called out as tricky.
- Study notes:
  `nbpf_prep_one()` is the core hardware policy function: it selects addressing modes, source/destination transfer sizes, block mode, SBE, and interrupt masking.
  Completion ownership is split: hard IRQ moves the running descriptor to `done`, tasklet finalizes cookies/callbacks and waits for user ACK before recycling.

## `sources/bpf-next/drivers/dma/of-dma.c`
Core DT helper library for DMA controller registration, lookup, routing, and client channel requests.

- Important symbols/config:
  Global `of_dma_list` plus `of_dma_lock` track registered controllers/routers.
  `of_dma_controller_register()` and `of_dma_router_register()` install translation callbacks and controller-private data.
  `of_dma_request_slave_channel()` matches `dma-names` entries to `dmas` phandles and asks the registered controller to translate them.
- Dependencies/integration:
  This file sits between DT client nodes and controller drivers such as `mxs`, `owl`, `pl330`, `nbpf`, etc.
  Supports simple filter-based translation (`of_dma_simple_xlate`) and direct channel-id matching (`of_dma_xlate_by_chan_id`).
- Risks:
  Controller discovery is pointer-equality on `device_node *`; stale/unfreed registrations would directly affect lookup.
  Router translation allocates route data before resolving the downstream controller, so cleanup paths matter.
  `of_dma_request_slave_channel()` returns `-EPROBE_DEFER` when the controller is not yet registered, which can hide “not found” vs “not ready” until integration is checked carefully.
- Study notes:
  Round-robin starting index (`last_index`) spreads requests across duplicate `dma-names`.
  The router path is worth tracing separately: translated `dma_spec` is produced first, then a real controller xlate is invoked, then optional `device_router_config()` runs on the resulting channel.

## `sources/bpf-next/drivers/dma/owl-dma.c`
Actions Semi Owl SoC DMA driver using `virt-dma`, with multiple virtual channels multiplexed onto a smaller set of physical channels and linked-list descriptors allocated from a DMA pool.

- Important symbols/config:
  `struct owl_dma_lli` stores the hardware link-list entry plus pool metadata.
  `struct owl_dma_txd` wraps a `virt_dma_desc` and owns an LLI list; it can represent normal or cyclic transfers.
  `struct owl_dma_pchan` models hardware channels; `struct owl_dma_vchan` models dmaengine-visible channels and slave config.
  `llc_hw_ctrla()` / `llc_hw_ctrlb()` convert register-style mode/interrupt bits into descriptor words.
- Dependencies/integration:
  DT properties `dma-channels` and `dma-requests` size physical vs virtual channel counts; `owl_dma_of_xlate()` maps a request cell to a `drq`.
  Exposes memcpy, slave SG, cyclic, config, pause/resume, terminate, and uses `of_dma_controller_register()`.
- Risks:
  Visible probable bug: `owl_dma_pause_pchan()` and `owl_dma_resume_pchan()` call `pchan_writel()` with swapped register/value arguments.
  Capability declaration looks inconsistent: `DMA_SLAVE` is set, but `directions` only advertises `DMA_MEM_TO_MEM`.
  `clk_prepare_enable(od->clk);` in probe ignores the return value.
  Physical-channel allocation is first-free scan under a controller lock; there is no fairness or reservation policy beyond that.
- Study notes:
  Transfer splitting is frame-based (`OWL_DMA_FRAME_MAX_LENGTH`) and each SG element becomes one LLI.
  IRQ handling is two-level: global pending bits are cleared first, then each active `vchan` completes or chains to the next descriptor.

## `sources/bpf-next/drivers/dma/pch_dma.c`
PCI DMAengine driver for Intel Topcliff / LAPIS PCH DMA controllers, using hardware descriptors chained through a DMA pool and per-channel tasklets.

- Important symbols/config:
  `struct pch_dma_desc_regs` matches the HW descriptor/register block: device addr, memory addr, size, next.
  `struct pch_dma_desc` adds dmaengine metadata plus a `tx_list` for SG chains.
  `struct pch_dma_chan` maintains `active_list`, `queue`, and `free_list`, plus direction and error state.
  Mode/control macros (`DMA_CTL0_*`, `DMA_DESC_*`) define one-shot vs scatter-gather operation and descriptor encoding.
- Dependencies/integration:
  PCI probe selects channel count from device ID table, maps BAR1, allocates a descriptor pool, registers one `dma_device`, and exposes slave-SG only.
  Power-management hooks snapshot/restore controller and channel registers.
- Risks:
  Visible API bug: `pd_tx_submit()` returns `0` and never assigns a cookie with `dma_cookie_assign()`, so dmaengine cookie tracking/status look broken in this snapshot.
  IRQ error handling for channels ≥8 uses `DMA_STATUS2_ERR(i)` with the full channel index, which is suspicious given the `STS2` bit layout.
  `pd_prep_slave_sg()` hard-fails on segment sizes above width-specific maxima; no fragmentation support is visible.
  The driver assumes channels are idle before freeing resources and uses `BUG_ON()` for invariant violations.
- Study notes:
  Submission model is immediate: if no active work, the descriptor starts in `tx_submit`; otherwise it is enqueued.
  SG chaining is done in software by linking `prev->regs.next |= desc->txd.phys` and keeping child descriptors on `first->tx_list`.

## `sources/bpf-next/drivers/dma/pl330.c`
Large ARM PL330 DMAengine driver that generates PL330 microcode at runtime, manages hardware threads/events, and supports memcpy, slave SG, and cyclic transfers with runtime PM.

- Important symbols/config:
  `struct pl330_config` mirrors hardware capabilities discovered from CR* registers.
  `struct pl330_thread` models one DMAC execution thread with two request slots and one event.
  `struct dma_pl330_desc` is the dmaengine descriptor carrying transfer parameters, request config, status, and queue links.
  The many `_emit_*()` helpers encode PL330 instructions; `_setup_req()` builds microcode into per-thread buffers.
- Dependencies/integration:
  AMBA driver with optional resets, DT-based quirks, `of_dma_controller_register()` for peripheral-channel lookup, and runtime PM/autosuspend.
  Exposes memcpy, slave SG, cyclic, pause, terminate, config, status, and uses a descriptor pool shared across logical channels.
- Risks:
  Complexity is high: there are two lock domains (`pl330->lock` and per-channel locks), tasklets at both DMAC and channel scope, and a two-slot hardware queue per thread.
  Pause is intentionally destructive: comments state resume is unsupported after pause because hardware cannot restore active transfers.
  Correctness depends on microcode buffer sizing (`mcbufsz`); oversize requests fail in `pl330_submit_req()`.
  Peripheral behavior changes under quirks such as broken `FLUSHP` and forced peripheral burst mode.
- Study notes:
  Read `pl330_submit_req() -> _prepare_ccr() -> _setup_req()` first; that is the end-to-end path from dmaengine descriptor to PL330 instruction stream.
  Runtime bookkeeping matters: `work_list` holds issued descriptors, `completed_list` holds callback-ready descriptors, and tasklets recycle or requeue cyclic work.

## `sources/bpf-next/drivers/dma/plx_dma.c`
Single-channel PCIe DMAengine driver for PLX/Microsemi switch hardware using an off-chip descriptor ring and write-back completion status.

- Important symbols/config:
  `struct plx_dma_hw_std_desc` is the hardware ring entry: source/destination address halves plus flags/size.
  `struct plx_dma_dev` owns the ring, head/tail indices, coherent descriptor memory, one DMA channel, ISR, and tasklet.
  `PLX_DESC_FLAG_VALID` and write-back status bits (`SUCCESS`, `RD_FAIL`, `WR_FAIL`) define the completion ABI.
- Dependencies/integration:
  PCI probe enables the device, maps BAR0, allocates one IRQ vector, registers a memcpy-only `dma_device`, and uses coherent memory for the descriptor ring.
  Completion path is `ISR -> tasklet -> plx_dma_process_desc() -> cookie complete -> callback/result`.
- Risks:
  `plx_dma_prep_memcpy()` intentionally returns with `ring_lock` held until `tx_submit()`; that unusual contract is fragile if a prepared descriptor is abandoned.
  There is no `device_terminate_all`; abort/stop handling exists only in resource teardown/remove paths.
  Ring space is single-producer/single-consumer style with one shared spinlock; backpressure is simply “no CIRC_SPACE”.
  Hardware control register sequencing is critical; stop waits up to 1s for graceful pause completion.
- Study notes:
  Descriptor completion is detected by the device clearing `PLX_DESC_FLAG_VALID` in the ring entry and writing back residue/error bits into the same word.
  `plx_dma_issue_pending()` does not ring a doorbell per descriptor; it just writes the controller start value after descriptors are marked valid.

## `sources/bpf-next/drivers/dma/ppc4xx/Makefile`
Minimal build glue for the PPC4xx DMA subdirectory.

- Important symbols/config:
  `obj-$(CONFIG_AMCC_PPC440SPE_ADMA) += adma.o` builds `adma.o` only when that Kconfig symbol is enabled.
- Dependencies/integration:
  This file contributes to the kernel build system only; no runtime behavior is present here.
- Risks:
  None in isolation beyond the obvious fact that this directory’s build is entirely gated by one config symbol.
- Study notes:
  Useful as a manifest hint: within `drivers/dma/ppc4xx`, `adma.o` is the only visible compilation target from this snippet.
