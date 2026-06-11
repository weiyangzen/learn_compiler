## `sources/bpf-next/drivers/dma/mcf-edma-main.c`
- Purpose: ColdFire-specific Freescale eDMA platform driver; wires generic `fsl-edma-common` logic into platform data, MMIO registers, IRQ layout, and dmaengine registration.
- Important symbols: `EDMA_CHANNELS=64`; `mcf_edma_tx_handler()` reads `inth`/`intl` as a 64-bit pending bitmap and dispatches `fsl_edma_tx_chan_handler()`; `mcf_edma_probe()` allocates `struct fsl_edma_engine` with flexible channel storage, sets `big_endian=1`, initializes per-channel TCD pointers, and publishes slave/cyclic dmaengine ops.
- Dependencies/integration: depends on platform data `struct mcf_edma_platform_data`, named IRQ resources (`edma-tx-*`, `edma-err`), and helper APIs from `fsl-edma-common.h`; exports `mcf_edma_filter_fn()` for DMA channel lookup by `srcid`.
- Risks/study notes: `mcf_edma_err_handler()` returns `IRQ_NONE` if `errh` is empty even after handling `errl`; upper-half error channels only set `status = DMA_ERROR` and skip `fsl_edma_err_chan_handler()`; IRQ setup uses `ret |= request_irq(...)`, which can blur the first error and does not unwind partially requested IRQs on failure.

## `sources/bpf-next/drivers/dma/mediatek/Kconfig`
- Purpose: Kconfig entries for three MediaTek DMA drivers: `MTK_HSDMA`, `MTK_CQDMA`, and `MTK_UART_APDMA`.
- Important configuration: all select `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `MTK_CQDMA` additionally selects `ASYNC_TX_ENABLE_CHANNEL_SWITCH`; UART APDMA depends on `OF && SERIAL_8250_MT6577`, binding it tightly to the MediaTek 8250 UART stack.
- Integration/study notes: this file defines feature gating only; runtime channel counts and capabilities are delegated to device tree and the individual drivers.

## `sources/bpf-next/drivers/dma/mediatek/Makefile`
- Purpose: build wiring for the MediaTek DMA subtree.
- Important configuration: `CONFIG_MTK_UART_APDMA`, `CONFIG_MTK_HSDMA`, and `CONFIG_MTK_CQDMA` map directly to `mtk-uart-apdma.o`, `mtk-hsdma.o`, and `mtk-cqdma.o`.
- Integration/study notes: no shared object is built here; common behavior is reused through `../virt-dma.h` inside each driver.

## `sources/bpf-next/drivers/dma/mediatek/mtk-cqdma.c`
- Purpose: dmaengine memcpy driver for MediaTek Command-Queue DMA, modeling many virtual channels (`vc`) over a small pool of physical channels (`pc`) with per-PC FIFO queues.
- Important symbols: `struct mtk_cqdma_vdesc` supports parent/child descriptor splitting for transfers larger than `MTK_CQDMA_MAX_LEN`; `mtk_cqdma_start()` programs split 32/64-bit addresses; `mtk_cqdma_issue_vchan_pending()` feeds VC-issued work into the PC queue; IRQ top half clears `INT_FLAG` and defers completion/next-start work to per-PC tasklets.
- Dependencies/integration: uses `virt-dma`, runtime PM, clocks, DT properties `dma-requests` and `dma-channels`, and OF DMA registration via `of_dma_xlate_by_chan_id`; exposes only `DMA_MEMCPY`.
- Risks/study notes: shared queue ordering and locking are central; `mtk_cqdma_probe()` defaults missing DT properties to 32 VCs / 3 PCs; removal tears down tasklets and IRQs explicitly; visible timeout/error paths mostly log and continue, so study how callers react to `DMA_ERROR` and partial queue progress.

## `sources/bpf-next/drivers/dma/mediatek/mtk-hsdma.c`
- Purpose: ring-based memcpy driver for MediaTek High-Speed DMA using one physical engine and multiple virtual channels.
- Important symbols: `struct mtk_hsdma_ring` holds coherent TX/RX descriptor rings plus `cb[]` metadata that maps RX completions back to `virt_dma_desc`s; `mtk_hsdma_issue_pending_vdesc()` slices a virtual transfer into PD-sized chunks (`MTK_HSDMA_MAX_LEN`) and pushes them into the hardware ring; `mtk_hsdma_free_rooms_in_ring()` is the core completion/reclaim path.
- Dependencies/integration: uses `virt-dma`, runtime PM, a SoC match table carrying `ddone/ls0` bit definitions, DT `dma-requests`, a single IRQ, and OF DMA xlate by channel ID; capability is `DMA_MEMCPY` only.
- Risks/study notes: one PC is shared across all VCs, so `hsdma->lock`, `vc.lock`, and `atomic_t nr_free` are key to reasoning; the driver cannot abort in-flight hardware descriptors and waits for them during `terminate_all`; `mtk_hsdma_probe()` calls `mtk_hsdma_hw_init()` without checking its return value, which is an obvious error-handling gap.

## `sources/bpf-next/drivers/dma/mediatek/mtk-uart-apdma.c`
- Purpose: MediaTek UART APDMA slave-DMA driver, exposing per-UART VFF rings as dmaengine slave channels for RX/TX.
- Important symbols: per-channel `struct mtk_chan` stores `dma_slave_config`, active descriptor, direction, IRQ, and RX residue state; `mtk_uart_apdma_start_tx()` and `_start_rx()` program VFF registers, thresholds, and optional high-address register `VFF_ADDR2`; `mtk_uart_apdma_prep_slave_sg()` only accepts `sglen == 1`.
- Dependencies/integration: depends on MediaTek 8250 UART binding, OF DMA xlate by channel ID, runtime PM, one MMIO resource and IRQ per channel, and `virt-dma`; supports `DMA_DEV_TO_MEM` and `DMA_MEM_TO_DEV` with 1-byte bus widths only.
- Risks/study notes: `tx_status()` always reports `c->rx_status`, so TX residue is not meaningful; alloc/free PM accounting looks suspicious because `alloc_chan_resources()` does `pm_runtime_resume_and_get()` then unconditional `pm_runtime_put_noidle()`, while free path does `pm_runtime_put_sync()`; pause/terminate manipulate registers directly and rely on `synchronize_irq()` for quiescence.

## `sources/bpf-next/drivers/dma/milbeaut-hdmac.c`
- Purpose: Socionext Milbeaut HDMAC slave-DMA driver for scatter-gather memory<->device transfers, implemented on top of `virt-dma`.
- Important symbols: `milbeaut_hdmac_desc` owns a copied SG array plus transfer direction; `milbeaut_chan_start()` converts one SG element into channel register state (`DMACA/DMACB/DMACSA/DMACDA`) and uses `slave_id` from OF xlate; `milbeaut_hdmac_interrupt()` advances `sg_cur`, completes the descriptor, and chains into the next queued transfer.
- Dependencies/integration: DT xlate uses `dma_get_any_slave_channel()` and then writes `slave_id`; driver supports pause/resume, `prep_slave_sg`, terminate, residue reporting, and OF DMA registration.
- Risks/study notes: residue math in `milbeaut_hdmac_tx_status()` sets `txstate->residue = -done` for the in-flight SG before adding queued lengths, which looks wrong; remove path explicitly warns that failed `dmaengine_terminate_sync()` can leak resources and return early; SG metadata is copied structurally, so correctness depends on SG DMA fields already being prepared by callers.

## `sources/bpf-next/drivers/dma/milbeaut-xdmac.c`
- Purpose: Socionext Milbeaut XDMAC memcpy-only dmaengine driver with one queued software descriptor per hardware channel.
- Important symbols: `milbeaut_xdmac_desc` is minimal (`len/src/dst`); `milbeaut_chan_start()` writes length and endpoints, normalizes source/destination burst fields, then sets `M10V_XDDES` start bits; completion IRQ acks `XDDSD`, completes the current descriptor, and starts the next one.
- Dependencies/integration: uses `virt-dma`, per-channel IRQs, OF simple xlate, and dmaengine `DMA_MEMCPY`; global enable/disable is handled by `M10V_XDACS_XE`.
- Risks/study notes: no residue computation beyond `dma_cookie_status`; addresses are written to 32-bit registers even though descriptor fields use `dma_addr_t`; remove path has the same “terminate failure can leak/use-after-free” warning pattern as `milbeaut-hdmac`.

## `sources/bpf-next/drivers/dma/mmp_pdma.c`
- Purpose: Marvell/Spacemit peripheral DMA driver supporting memcpy, slave SG, and cyclic modes, with an ops table abstracting 32-bit versus 64-bit/LPAE descriptor formats.
- Important symbols: `struct mmp_pdma_ops` centralizes register and descriptor address access; channels maintain `chain_pending`, `chain_running`, optional `cyclic_first`, a per-channel descriptor pool, and an optional bound physical channel `phy`; `start_pending_queue()` binds a free hardware channel and programs the first descriptor address; `mmp_pdma_residue()` walks running descriptors against live hardware addresses.
- Dependencies/integration: uses platform data or DT for channel count, optional shared-versus-per-channel IRQ topology, OF DMA xlate via request-line argument (`drcmr`), clock/reset helpers, and `dma_pool`-allocated software/hardware descriptors.
- Risks/study notes: `mmp_pdma_prep_slave_sg()` uses `avail = sg_dma_len(sgl)` inside the SG loop instead of `sg_dma_len(sg)`, which is a visible bug for multi-entry SG lists; some slave-prep paths write `desc.dsadr/dtadr` directly instead of going through 64-bit ops helpers; terminate/free logic is list-centric and relies on callers not racing active hardware after `disable_chan()`.

## `sources/bpf-next/drivers/dma/mmp_tdma.c`
- Purpose: Marvell two-channel DMA driver aimed at cyclic slave transfers for audio/SSP-like use cases, backed by SRAM descriptors from a `gen_pool`.
- Important symbols: `mmp_tdma_desc` is a 4-word hardware descriptor; `mmp_tdma_prep_dma_cyclic()` allocates a circular descriptor array in SRAM, fills `nxt_desc` as a ring, and stores buffer/period metadata for residue; `mmp_tdma_config_chan()` encodes burst and sample-size policy differently for `MMP_AUD_TDMA` versus `PXA910_SQU`.
- Dependencies/integration: uses OF match data to choose controller type, optional shared/per-channel IRQs, OF DMA xlate by explicit channel ID, and a DT `asram` pool; exports cyclic slave DMA plus pause/resume/terminate.
- Risks/study notes: `mmp_tdma_tx_submit()` returns `0` and never assigns a DMA cookie, which breaks normal dmaengine completion tracking; `mmp_tdma_probe()` calls `dmaenginem_async_device_register()` as spelled here, which is an obvious compile-time/API typo unless a matching symbol exists elsewhere; remove path only frees OF controller registration and does not unregister the dmaengine device.

## `sources/bpf-next/drivers/dma/moxart-dma.c`
- Purpose: MOXART APB DMA slave-DMA driver with four channels, `virt-dma` queueing, and explicit SG stepping in the IRQ handler.
- Important symbols: `moxart_desc` is a flexible-array virtual descriptor carrying copied SG entries, transfer direction, device address, and an encoded element-size selector `es`; `moxart_slave_config()` programs width, increment mode, and request-line selection into the controller’s `CTRL`; `moxart_dma_start_sg()` programs one SG fragment at a time and `moxart_dma_interrupt()` advances `sgidx` until completion.
- Dependencies/integration: DT xlate supplies the handshake line number; driver supports slave SG only, exposes residue through `moxart_tx_status()`, and uses a single shared IRQ for all four channels.
- Risks/study notes: cycle accounting looks suspect because `moxart_set_transfer_params()` uses `len >> sglen_div` where `sglen_div` is bytes-per-element, not log2(bytes); the in-flight residue path mirrors this with `completed_cycles << es_bytes[...]`; `moxart_dma_interrupt()` always returns `IRQ_HANDLED`, so it assumes the line is dedicated.

## `sources/bpf-next/drivers/dma/mpc512x_dma.c`
- Purpose: Freescale MPC512x/MPC8308 DMA engine driver supporting memcpy plus limited slave SG transfers through software-managed Transfer Control Descriptors (TCDs).
- Important symbols: `struct mpc_dma_tcd` mirrors hardware TCD layout; each channel owns `free/prepared/queued/active/completed` descriptor lists and cached peripheral settings; `mpc_dma_execute()` coalesces queued descriptors into one hardware chain by programming `dlast_sga/e_sg/start`; IRQs move `active` to `completed`, and a tasklet runs callbacks and returns descriptors to `free`.
- Dependencies/integration: supports 64-channel MPC512x and 16-channel MPC8308 variants, different start semantics for software-triggered versus request-line-driven transfers, OF registration via `of_dma_xlate_by_chan_id`, and coherent TCD storage per channel.
- Risks/study notes: slave SG is intentionally restricted to `sg_len == 1`; `mpc_dma_prep_slave_sg()` uses `list_first_entry(&mchan->free, ...)` without an emptiness check, which is unsafe on an empty free list; the header comment’s alignment/maxburst restrictions are enforced in pieces across config and prep code, so this file is worth reading together with its top-of-file limitations block.

## `sources/bpf-next/drivers/dma/mv_xor.c`
- Purpose: Marvell XOR engine driver exposing XOR, memcpy, and interrupt offload through async_tx/dmaengine, with support for Orion, Armada 38x, and Armada 37xx variants.
- Important symbols: descriptor life cycle revolves around `mv_xor_desc_slot`, `mv_desc_init()/mv_desc_set_src_addr()/mv_desc_set_next_desc()`, per-channel lists (`free_slots`, `allocated_slots`, `chain`, `completed_slots`), and `mv_chan_slot_cleanup()` which reconciles software queues with hardware descriptor status; probe-time self-tests validate both memcpy and XOR paths.
- Dependencies/integration: integrates MBUS window programming for non-DRAM addresses, per-channel IRQs, optional clock gating, DT child nodes or platform data for channel capability masks, and async_tx dependency chaining; `MV_XOR_THRESHOLD` batching is effectively disabled by being `1`.
- Risks/study notes: error paths in `mv_xor_prep_dma_xor()` can return `NULL` after a slot has already been allocated, leaking it from the pool; channel registration is silently skipped once `mv_xor_engine_count >= max_engines`, so platform behavior depends on CPU count and probe ordering; suspend/resume restores config/mask registers but assumes DMA quiescence comes from higher layers.

## `sources/bpf-next/drivers/dma/mv_xor.h`
- Purpose: shared register, descriptor, pool, and struct definitions for the Marvell XOR driver.
- Important symbols/configuration: `MV_XOR_SLOT_SIZE=64`, `MV_XOR_POOL_SIZE`, `MV_XOR_MIN_BYTE_COUNT`, register access macros for low/high MMIO blocks, interrupt cause masks, MBUS window macros, and endian-specific `struct mv_xor_desc` layouts with `mv_phy_src_idx()` to compensate for descriptor swapping on big-endian systems.
- Integration/study notes: `struct mv_xor_chan` embeds dmaengine objects, slot lists, descriptor pool addresses, dummy buffers for `DMA_INTERRUPT`, and saved suspend state; `struct mv_xor_device` caches MBUS window ranges used by `mv_xor_add_io_win()`.
- Risks: `mv_hw_desc_slot_idx()` shifts by 5 bytes (`<< 5`) despite `MV_XOR_SLOT_SIZE` being 64 bytes, which is inconsistent on its face and worth verifying against actual usage; several constants reuse the same bit position in different fields, so field context matters when reading the driver.
