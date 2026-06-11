## `sources/bpf-next/drivers/dma/dw/regs.h`
- Purpose: register map and core data structures for Synopsys DesignWare AHB DMA (`dw_dmac`) and iDMA32 variants; this is the ABI-facing hardware contract layer for channel/device code.
- Important symbols: `struct dw_dma_regs`, `struct dw_dma_chan_regs`, `struct dw_dma_chan`, `struct dw_dma`, `struct dw_lli`, `struct dw_desc`; many `DWC_*`/`DW_*` bitfield macros encode CTL/CFG/LLP/DWC_PARAMS/DW_PARAMS semantics.
- Dependencies/integration: uses dmaengine types, Linux MMIO helpers, `hi_lo_readq/hi_lo_writeq` for 64-bit non-atomic register access, and `internal.h` for platform-private definitions such as channel count and slave config types. `channel_readl()/dma_readl()` abstract per-channel vs global MMIO.
- Risks/study notes: `DW_REG(name)` deliberately pads register layout, so any consumer must preserve this exact structure packing. iDMA32 has subtly different field widths (`IDMA32C_*` vs `DWC_*`), so shared code must route through function pointers in `struct dw_dma` instead of assuming one format.

## `sources/bpf-next/drivers/dma/dw/rzn1-dmamux.c`
- Purpose: OF DMA router for Renesas RZ/N1 DMAMUX; translates a 6-cell DT spec into a selected DMA master and a sysctrl-programmed mux route.
- Important symbols: `RNZ1_DMAMUX_NCELLS`, `RZN1_DMAMUX_MAX_LINES`, `struct rzn1_dmamux_data`, `rzn1_dmamux_route_allocate()`, `rzn1_dmamux_free()`, `of_dma_router_register()`.
- Dependencies/integration: depends on `dma_router`, OF phandle parsing, platform-driver lifecycle, and `r9a06g032_sysctrl_set_dmamux()` to program SoC mux bits. It rewrites `dma_spec->np` to the chosen `"dma-masters"` target and returns per-route state for later unmap.
- Risks/study notes: `used_chans` bitmap is only `2 * RZN1_DMAMUX_LINES_PER_CTLR` bits (32), while the code accepts `req_idx < 64`; `test_and_set_bit()`/`clear_bit()` on indices 32-63 would overrun the bitmap. Also note the route allocator mutates `dma_spec->args_count` in place and assumes last two DT args are mux-only metadata.

## `sources/bpf-next/drivers/dma/ep93xx_dma.c`
- Purpose: full dmaengine driver for Cirrus EP93xx, covering both M2P and M2M controller blocks, descriptor lifecycle, IRQ handling, and OF channel translation.
- Important symbols: `struct ep93xx_dma_engine`, `struct ep93xx_dma_chan`, `struct ep93xx_dma_desc`; hw hooks `hw_setup/hw_submit/hw_interrupt`; prep paths `ep93xx_dma_prep_dma_memcpy()`, `_prep_slave_sg()`, `_prep_dma_cyclic()`.
- Dependencies/integration: built on dmaengine cookies, tasklets, clk/IRQ management, OF DMA controller registration, and per-channel `dma_slave_config`. Software “flattens” descriptor chains because hardware lacks real linked descriptors.
- Risks/study notes: behavior differs sharply between M2P and M2M paths; `m2m_hw_interrupt()` relies on controller FSM state because DONE is unreliable. Shutdown/synchronize paths spin or `schedule()` until hardware settles, so this code is sensitive to stuck hardware. Descriptor reuse depends on `async_tx_test_ack()`, making ack discipline important for callers.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Kconfig`
- Purpose: Kconfig entry enabling the DPAA2 qDMA driver as `CONFIG_FSL_DPAA2_QDMA`.
- Important configuration: `tristate`, `depends on ARM64`, `depends on FSL_MC_BUS && FSL_MC_DPIO`, and `select DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`.
- Dependencies/integration: constrains the driver to NXP DPAA2 MC bus environments with DPIO support; no standalone platform build path is exposed here.
- Study notes: the driver is intended as an MC-bus DMA engine, not a generic MMIO DMA block.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Makefile`
- Purpose: build glue for the DPAA2 qDMA subsystem.
- Important symbols: `obj-$(CONFIG_FSL_DPAA2_QDMA) += dpaa2-qdma.o dpdmai.o`.
- Dependencies/integration: links both the dmaengine frontend (`dpaa2-qdma.o`) and the MC command wrapper layer (`dpdmai.o`) into the feature.
- Study notes: `dpaa2-qdma.h` is shared private header; there is no separate library object.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.c`
- Purpose: dmaengine frontend for NXP DPAA2 qDMA over DPDMAI/DPIO, handling channel resource pools, enqueue, completion notification, and MC-object bring-up/teardown.
- Important symbols: `dpaa2_qdma_alloc_chan_resources()`, `dpaa2_qdma_request_desc()`, `dpaa2_qdma_prep_memcpy()`, `dpaa2_qdma_issue_pending()`, `dpaa2_qdma_fqdan_cb()`, `dpaa2_qdma_probe()/remove()/shutdown()`.
- Dependencies/integration: uses virt-dma, DMA pools for frame descriptors/frame lists/source-destination descriptors, DPIO notification store APIs, MC portal APIs, and `dpdmai_*` command wrappers. Completion path matches returned frame descriptors against `comp_used`.
- Risks/study notes: `smmu_disable` is a global static toggle, so one probed device with an IOMMU changes behavior for all instances. Completion lookup is linear across all channels and in-flight descriptors. Probe/remove paths do substantial manual unwind; ordering bugs here would be costly because MC object, DPIO service, and dmaengine registration are tightly coupled.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.h`
- Purpose: private ABI for DPAA2 qDMA descriptors, channel/engine state, and per-priority DPIO binding state.
- Important symbols: `struct dpaa2_qdma_sd_d`, `struct dpaa2_qdma_chan`, `struct dpaa2_qdma_comp`, `struct dpaa2_qdma_engine`, `struct dpaa2_qdma_priv`, plus QDMA FD/FL command macros like `QDMA_SD_CMD_RDTTYPE_COHERENT`.
- Dependencies/integration: couples the frontend to `dpdmai.h`, DPAA2 frame descriptor types, virt-dma, IOMMU/MC portal state, and SoC-specific write-transaction fixup via `soc_fixup_tuning`.
- Risks/study notes: packed bitfields in `struct dpaa2_qdma_sd_d` are hardware-format sensitive. `NUM_CH` is fixed at 8 in the engine array, so scaling is compile-time, unlike several other DMA drivers here.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.c`
- Purpose: low-level Management Complex command wrappers for DPDMAI objects.
- Important symbols: `dpdmai_open/close/destroy/enable/disable/reset/get_attributes/set_rx_queue/get_rx_queue/get_tx_queue`; command/response structs like `dpdmai_cmd_queue`, `dpdmai_rsp_get_attributes`.
- Dependencies/integration: uses `mc_encode_cmd_header()`, `mc_send_command()`, little-endian packing helpers, and tokens returned by the MC firmware protocol. This is the control-plane backend for `dpaa2-qdma.c`.
- Risks/study notes: this file is protocol glue, so struct layouts and command IDs are effectively firmware ABI. The queue command struct overlays request/response fields, so callers must understand which members are valid in each direction.

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.h`
- Purpose: public-ish private header defining DPDMAI firmware protocol constants, queue config structs, and wrapper prototypes.
- Important symbols: version constants `DPDMAI_VER_MAJOR/MINOR`, command IDs `DPDMAI_CMDID_*`, queue option bits, `struct dpdmai_attr`, `struct dpdmai_rx_queue_cfg`, `struct dpdmai_rx_queue_attr`.
- Dependencies/integration: consumed by both the MC wrapper implementation and the qDMA frontend; its enums/structs mirror MC object semantics rather than Linux dmaengine abstractions.
- Study notes: priority/queue counts are small and fixed (`DPDMAI_PRIO_NUM`, `DPDMAI_MAX_QUEUE_NUM`), so callers should not assume arbitrary queue topology.

## `sources/bpf-next/drivers/dma/fsl-edma-common.c`
- Purpose: shared implementation for multiple Freescale/NXP eDMA generations: descriptor allocation, TCD construction, request enable/disable, mux setup, residue reporting, memcpy/slave/cyclic prep, and generic channel lifecycle.
- Important symbols: `fsl_edma_fill_tcd()`, `fsl_edma_set_tcd_regs()`, `fsl_edma_prep_slave_sg()`, `fsl_edma_prep_dma_cyclic()`, `fsl_edma_prep_memcpy()`, `fsl_edma_issue_pending()`, `fsl_edma_alloc/free_chan_resources()`.
- Dependencies/integration: relies on `fsl-edma-common.h` accessor macros to abstract 32/64-bit TCDs, endianness, and v2/v3/v4 register layouts. Hooks are called by SoC-specific probe/IRQ code in `fsl-edma-main.c`.
- Risks/study notes: minor-loop-offset encoding is central for FIFO/windowed peripherals and easy to misread. Residue computation reads live hardware addresses and reconstructs progress heuristically. Several code paths branch on driver flags, so behavior must be traced together with the matched `drvdata`.

## `sources/bpf-next/drivers/dma/fsl-edma-common.h`
- Purpose: core definitions for the eDMA family: register bits, TCD layouts, driver flags, per-channel/engine structs, MMIO helpers, and tracepoint inclusion.
- Important symbols: `struct fsl_edma_hw_tcd`, `struct fsl_edma_hw_tcd64`, `struct fsl_edma3_ch_reg`, `struct fsl_edma_chan`, `struct fsl_edma_engine`, `struct fsl_edma_drvdata`; flags like `FSL_EDMA_DRV_SPLIT_REG`, `FSL_EDMA_DRV_TCD64`, `FSL_EDMA_DRV_ERRIRQ_SHARE`.
- Dependencies/integration: uses `_Generic` heavily to abstract register/TCD width and endian conversion; includes `fsl-edma-trace.h` after type definitions so trace events can decode TCD contents.
- Risks/study notes: this header is the abstraction boundary for multiple incompatible hardware generations. `edma_writeb()/writew()` intentionally swap byte offsets for big-endian IP, so raw pointer arithmetic elsewhere must stay consistent with these helpers.

## `sources/bpf-next/drivers/dma/fsl-edma-main.c`
- Purpose: platform-driver front end for Freescale/NXP eDMA variants; handles SoC match data, IRQ topology, DT channel translation, PM-domain hookup, probe/remove, and DMA device registration.
- Important symbols: `fsl_edma_probe()`, `fsl_edma_xlate()`, `fsl_edma3_xlate()`, multiple IRQ init paths (`fsl_edma_irq_init`, `fsl_edma2_irq_init`, `fsl_edma3_irq_init`, `fsl_edma3_or_irq_init`), and per-SoC `struct fsl_edma_drvdata` instances.
- Dependencies/integration: plugs common routines from `fsl-edma-common.c` into dmaengine ops; selects xlate function based on whether DMAMUX resources exist; handles suspend-late/resume-early because clients depend on the engine.
- Risks/study notes: this file is heavily flag-driven; understanding a given SoC requires pairing its compatible string with the chosen `drvdata`. `fsl_edma_probe()` calls `dmaenginem_async_device_register()`, which appears inconsistent with the usual dmaengine API naming and is worth verifying. DT argument interpretation differs between classic DMAMUX and eDMA3+ paths.

## `sources/bpf-next/drivers/dma/fsl-edma-trace.c`
- Purpose: instantiates the tracepoints declared in `fsl-edma-trace.h`.
- Important symbols: `CREATE_TRACE_POINTS` and inclusion of `fsl-edma-common.h`.
- Dependencies/integration: no logic; required so the trace event definitions become concrete symbols at link time.
- Study notes: all meaningful trace formatting lives in the header.

## `sources/bpf-next/drivers/dma/fsl-edma-trace.h`
- Purpose: tracepoint definitions for register I/O and TCD content logging in the eDMA driver family.
- Important symbols: event classes `edma_log_io`, `edma_log_tcd`; events `edma_readl/writel/readw/writew/readb/writeb` and `edma_fill_tcd`.
- Dependencies/integration: depends on `fsl_edma_engine` base address for offset logging and on `fsl_edma_get_tcd_to_cpu()` helpers to print either 32-bit or 64-bit TCDs uniformly.
- Study notes: useful for reconstructing programmed DMA transactions without instrumenting core logic; output is designed around MMIO offsets and decoded TCD fields.

## `sources/bpf-next/drivers/dma/fsl-qdma.c`
- Purpose: dmaengine memcpy driver for NXP Layerscape qDMA using command/status queues, per-queue DMA pools, and queue IRQ completions.
- Important symbols: `struct fsl_qdma_format`, `struct fsl_qdma_queue`, `struct fsl_qdma_comp`, `fsl_qdma_reg_init()`, `fsl_qdma_prep_memcpy()`, `fsl_qdma_enqueue_desc()`, `fsl_qdma_queue_transfer_complete()`.
- Dependencies/integration: uses virt-dma, DT-provided queue topology (`dma-channels`, `fsl,dma-queues`, `queue-sizes`, `status-sizes`, block count/offset), and MMIO register programming for controller/block/status spaces. Channels are mapped onto queues round-robin.
- Risks/study notes: queue completion bookkeeping is subtle and uses per-CPU “previous status” state to suppress duplicate status entries. `fsl_qdma_queue_handler()` checks `if (id < 0 && id > fsl_qdma->block_number)`, which can never be true; that looks like a latent bounds-check bug. The driver only advertises memcpy, despite having OF integration expectations in remove.

## `sources/bpf-next/drivers/dma/fsl_raid.c`
- Purpose: dmaengine/async-tx offload driver for Freescale RAID Engine, supporting XOR, PQ, and memcpy by building hardware compound frames and command descriptor blocks per job ring.
- Important symbols: `fsl_re_prep_dma_xor()`, `fsl_re_prep_dma_pq()`, `fsl_re_prep_dma_memcpy()`, `fsl_re_issue_pending()`, `fsl_re_dequeue()`, `fsl_re_chan_probe()`, `fsl_re_probe()`.
- Dependencies/integration: integrates with Linux async_tx/dmaengine, DT child nodes for job queues/rings, DMA pools for compound-frame/CDB buffers and hardware ring memory, and big-endian MMIO registers. Hardware ordering is maintained through inbound/outbound job rings.
- Risks/study notes: error handling is intentionally minimal; comments state upper layers cannot recover cleanly. Completion matching scans active software descriptors against returned hardware descriptors by address. Some visible checks use pointer-vs-integer style (`if (desc <= 0)`), worth verifying. RAID6 continuation flags (`DMA_PREP_CONTINUE`, `DMA_PREP_PQ_DISABLE_P`) materially change descriptor construction.

## `sources/bpf-next/drivers/dma/fsl_raid.h`
- Purpose: hardware-format and driver-private definitions for the Freescale RAID Engine.
- Important symbols: register block structs `fsl_re_ctrl`, `fsl_re_chan_cfg`; descriptor structs `fsl_re_hw_desc`, `fsl_re_cmpnd_frame`, `fsl_re_move_cdb`, `fsl_re_xor_cdb`, `fsl_re_pq_cdb`; driver state structs `fsl_re_drv_private`, `fsl_re_chan`, `fsl_re_desc`.
- Dependencies/integration: consumed directly by `fsl_raid.c`; defines the command opcodes, compound-frame sizing/alignment, ring geometry, and job-ring register semantics that govern the driver’s on-wire/on-hardware format.
- Risks/study notes: frame/CDB sizing macros (`FSL_RE_CF_DESC_SIZE`, `FSL_RE_CF_CDB_SIZE`) are derived from worst-case source counts and alignment assumptions, so any future source-count expansion would require synchronized ABI changes. This file mixes hardware register layout, command encoding, and software queue state in one place, which makes it the best starting point for reverse-mapping driver behavior.
