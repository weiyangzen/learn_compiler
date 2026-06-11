## `sources/bpf-next/drivers/dma/timb_dma.c`
Implements a Timberdale FPGA platform DMAengine driver with per-channel descriptor pools, SG slave transfers, IRQ/tasklet completion, and platform-data-based channel layout.

- Purpose: exposes Timberdale RX/TX DMA instances as `dmaengine` slave channels; even channel IDs are RX (`DMA_DEV_TO_MEM`), odd are TX (`DMA_MEM_TO_DEV`).
- Important symbols/configuration: `struct timb_dma`, `struct timb_dma_chan`, `struct timb_dma_desc`; register map macros like `TIMBDMA_ISR/IPR/IER`, RX/TX per-instance offsets, `TIMB_DMA_DESC_SIZE`; `td_probe()` consumes `struct timb_dma_platform_data` and computes channel MMIO base from instance/role.
- Descriptor model: each software descriptor owns a small DMA-mapped byte array (`desc_list`) encoding hardware descriptors in `td_fill_desc()`; last element sets bit `0x02`, base control byte is `0x21`.
- Execution path: `td_prep_slave_sg()` validates SG entries, fills descriptor bytes, syncs for device; `td_tx_submit()` moves first request to `active_list` or queues it; `__td_start_dma()` programs RX/TX descriptor address registers and optionally enables per-channel IRQ; completion runs through tasklet/`td_issue_pending()`.
- Dependencies/integration: uses generic `dmaengine.h` helper APIs (`dma_cookie_*`, `dma_descriptor_unmap`, callbacks), platform resources (`request_mem_region`, `ioremap`, IRQ), and Timberdale platform data from `<linux/timb_dma.h>`.
- Risks: `td_prep_slave_sg()` checks `desc_usage > td_desc->desc_list_len` before writing, so exact-boundary overflow is possible because the subsequent `TIMB_DMA_DESC_SIZE` write can run past the buffer; `tdchantotd()` reconstructs parent by pointer arithmetic, tightly coupling layout to flexible-array packing; TX stop is explicitly unsupported in `__td_finish()`.
- Study notes: track the three lists (`active_list`, `queue`, `free_list`) and the split completion paths (`td_issue_pending()` polling/ack path vs `td_tasklet()` IRQ path); channel-direction validation is based entirely on platform data and channel parity.

## `sources/bpf-next/drivers/dma/txx9dmac.c`
Main DMAengine driver for Toshiba TXx9 DMAC, supporting both memcpy and slave SG modes, 32-bit or 64-bit register layouts, chained descriptors, and either shared-device or per-channel IRQ topologies.

- Purpose: wraps TXx9 DMA controller channels as separate `dma_device` instances, with one optional public memcpy channel and private slave channels.
- Important symbols/configuration: register accessor layers (`channel*_readl/readq`, `dma*_readl`), `TXX9_DMA_MAX_COUNT`, `TXX9_DMA_INITIAL_DESC_COUNT`, queue helpers like `txx9dmac_first_active()`; probe split between controller `txx9dmac_probe()` and per-channel `txx9dmac_chan_probe()`.
- Descriptor model: `struct txx9dmac_desc` contains one hardware descriptor plus a `tx_list` of chained child descriptors; `txx9dmac_prep_dma_memcpy()` and `txx9dmac_prep_slave_sg()` build linked chains by writing the next descriptor address into `CHAR`.
- Execution path: descriptors are queued by `txx9dmac_tx_submit()`, then `txx9dmac_issue_pending()` either starts the controller (`txx9dmac_dostart()`) or dynamically extends the active chain (`txx9dmac_chain_dynamic()`) when hardware supports SMPCHN.
- Completion/error handling: tasklets scan hardware `CSR`/`CHAR` state in `txx9dmac_scan_descriptors()` to identify completed descriptors; abnormal chain completion goes through `txx9dmac_handle_error()`, which logs, clears error bits, restarts, and then pretends the bad descriptor completed successfully.
- Dependencies/integration: depends on `txx9dmac.h` for register structs/bit definitions and on platform data objects linking channel devices to the controller device; uses `dmaengine` mapping/cookie/callback helpers extensively.
- Risks: error handling intentionally converts hardware faults into logical completion, so callers do not see DMA errors; descriptor allocation is partly dynamic (`GFP_ATOMIC`) if freelist scan fails, which can hide resource sizing issues; memcpy preparation includes SoC-specific transfer-size workarounds that are easy to miss during behavior analysis.
- Study notes: understand the distinction between simple-chain vs full descriptor mode from the header, because much of the control-bit behavior (`INTENT`, `SMPCHN`, per-desc `CCR`) changes under that compile-time switch.

## `sources/bpf-next/drivers/dma/txx9dmac.h`
Header defining TXx9 DMAC register layout, bitfields, core driver structs, and compile-time abstraction over SoC/endianness/simple-chain differences.

- Purpose: central ABI/header for `txx9dmac.c`, including MMIO struct layouts for 32-bit vs 64-bit register files and descriptor formats.
- Important symbols/configuration: `struct txx9dmac_cregs`, `struct txx9dmac_regs`, `struct txx9dmac_desc`, `struct txx9dmac_chan`, `struct txx9dmac_dev`; bit macros for `MCR`, `CCR`, and `CSR`.
- Compile-time behavior: `CONFIG_MACH_TX49XX` enables `txx9_dma_have_SMPCHN()` and `TXX9_DMA_USE_SIMPLE_CHAIN`; endianness selects `CCR_LE`/`MCR_LE` and padding order via `TXX9_DMA_REG32(name)`.
- Descriptor abstraction: in simple-chain mode the hardware descriptor is reduced to `CHAR/SAR/DAR/CNTR`; otherwise the full channel-register layout becomes the descriptor layout and helpers mutate per-descriptor `SAIR/DAIR/CCR/INTENT`.
- Integration role: helper inlines such as `txx9dmac_desc_set_nosimple()`, `txx9dmac_chan_set_INTENT()`, and `is_dmac64()` let the C file avoid scattering preprocessor conditionals.
- Risks: structure layout is part of the hardware-facing ABI, so endianness/padding macros are critical; the meaning of `INTENT` and whether interrupts are per-channel or per-descriptor depends on build target, which can change runtime semantics without touching the `.c` file.
- Study notes: this header is the key to interpreting register accessor code and descriptor preparation in `txx9dmac.c`; read it before tracing transfer setup.

## `sources/bpf-next/drivers/dma/uniphier-mdmac.c`
DMAengine slave-only driver for UniPhier MIO DMAC using `virt-dma`, one SG element per hardware transaction, per-channel shared IRQs, and device-tree registration.

- Purpose: provides private memory-to-device and device-to-memory channels for the UniPhier MIO DMAC.
- Important symbols/configuration: `struct uniphier_mdmac_desc`, `struct uniphier_mdmac_chan`, `struct uniphier_mdmac_device`; channel register offsets under `UNIPHIER_MDMAC_CH_OFFSET/STRIDE`; `UNIPHIER_MDMAC_SLAVE_BUSWIDTHS`.
- Execution model: `uniphier_mdmac_prep_slave_sg()` stores caller SG metadata in a virtual descriptor; `uniphier_mdmac_handle()` programs exactly one SG chunk into registers, enables DONE IRQ, and starts the selected channel via the global `CMD` register.
- Completion path: ISR reads `IRQ_DET`, clears latched bits via `IRQ_REQ`, advances `sg_cur`, completes the virtual descriptor when all segments are done, then immediately starts the next segment or next queued descriptor.
- Dependencies/integration: layered on `virt-dma` (`vchan_tx_prep`, `vchan_issue_pending`, `vchan_cookie_complete`, `vchan_synchronize`), platform clock API, and OF DMA controller registration with `of_dma_xlate_by_chan_id`.
- Risks: device address registers are written as `0` in slave mode, so the real peripheral-side address must be implied by hardware wiring rather than per-transfer config; abort completion is inferred by `mc->md == NULL`, because DONE also fires on abort; residue is segment-granular, not byte-perfect across in-flight SG transitions.
- Study notes: there is no `device_config` hook, which reinforces that addressing is fixed by hardware/channel identity; unlike `uniphier-xdmac`, this block is not general-purpose memcpy-capable.

## `sources/bpf-next/drivers/dma/uniphier-xdmac.c`
UniPhier external DMA controller driver supporting memcpy and slave SG through `virt-dma`, with DT-based channel/request-factor binding and node-based transfer splitting.

- Purpose: exposes up to 16 external DMA channels for MEM<->DEV and MEM<->MEM operations.
- Important symbols/configuration: `struct uniphier_xdmac_desc_node` and flexible-array `struct uniphier_xdmac_desc`; register fields like `XDMAC_TFA`, `XDMAC_SADM/DADM`, `XDMAC_ITS`, `XDMAC_TNUM`; `XDMAC_MAX_WORDS` and `XDMAC_MAX_WORD_SIZE` bound transfers.
- Execution model: `uniphier_xdmac_prep_dma_memcpy()` and `uniphier_xdmac_prep_slave_sg()` precompute a list of transfer nodes with source/destination addresses, burst size, and burst count; `uniphier_xdmac_chan_start()` programs one node at a time.
- Configuration path: `uniphier_xdmac_slave_config()` stores `dma_slave_config`; OF DMA translation (`of_dma_uniphier_xlate`) assigns `chan_id` and per-channel `req_factor` from phandle args.
- Completion/error handling: a single shared IRQ iterates all channels; per-channel handler advances `cur_node`, completes descriptors with `vchan_cookie_complete()`, or logs and stops on error.
- Dependencies/integration: uses `virt-dma`, OF DMA controller registration, and Linux bitfield helpers (`FIELD_PREP`) to encode bus widths and request timing.
- Risks: slave SG rejects any segment whose length is not an integer multiple of `maxburst * buswidth`; memcpy descriptor splitting computes `nr = 1 + len / XDMAC_MAX_WORD_SIZE`, which can over-allocate one node for exact multiples; `device_tx_status` is just `dma_cookie_status`, so there is no residue computation.
- Study notes: this driver treats MEM-side width as forced 8-byte for many cases and only the device side honors configured buswidth; channel phandle args are semantically important because they supply hardware request pacing.

## `sources/bpf-next/drivers/dma/virt-dma.c`
Core reusable implementation for virtual DMA channels/descriptors used by multiple DMAengine drivers in this subset.

- Purpose: provides queueing, submission, callback scheduling, descriptor reuse, and cleanup primitives for drivers that manage hardware separately but want standard DMAengine bookkeeping.
- Important symbols/configuration: `vchan_tx_submit()`, `vchan_tx_desc_free()`, `vchan_find_desc()`, `vchan_dma_desc_free_list()`, `vchan_init()`; tasklet callback `vchan_complete()`.
- Execution model: submission assigns a cookie then moves descriptors from `desc_allocated` to `desc_submitted`; drivers later splice `desc_submitted` into `desc_issued`, and completion moves descriptors into `desc_completed` for tasklet-driven callback/free.
- Callback behavior: `vchan_complete()` handles one pending cyclic callback via `vc->cyclic`, then drains the completed list, invokes per-descriptor callbacks, and finalizes each descriptor through `vchan_vdesc_fini()`.
- Dependencies/integration: tightly coupled with inline helpers in `virt-dma.h`; used by UniPhier and Xilinx XDMA drivers here.
- Risks: state is distributed across five internal lists plus an optional `cyclic` pointer, so drivers must respect locking and list transitions exactly; `vchan_find_desc()` only searches `desc_issued`, not submitted/allocated/completed lists.
- Study notes: this file is generic infrastructure, not hardware-specific logic; understanding its lifecycle explains how `virt-dma`-based drivers can stay small.

## `sources/bpf-next/drivers/dma/virt-dma.h`
Inline API and data structures for `virt-dma`, defining the virtual descriptor/channel state machine used by several DMA drivers.

- Purpose: exposes `struct virt_dma_desc` and `struct virt_dma_chan` plus inline helpers for prepare, issue, complete, terminate, synchronize, and resource teardown.
- Important symbols/configuration: descriptor lists `desc_allocated`, `desc_submitted`, `desc_issued`, `desc_completed`, `desc_terminated`; helpers `vchan_tx_prep()`, `vchan_issue_pending()`, `vchan_cookie_complete()`, `vchan_vdesc_fini()`, `vchan_terminate_vdesc()`, `vchan_get_all_descriptors()`, `vchan_synchronize()`.
- Integration role: drivers allocate a container struct embedding `virt_dma_desc`, call `vchan_tx_prep()` in their prep routines, move work into hardware when `vchan_issue_pending()` reports issued descriptors, and call `vchan_cookie_complete()` or `vchan_cyclic_callback()` from IRQ/tasklet context.
- Reuse semantics: `vchan_vdesc_fini()` either returns a descriptor to `desc_allocated` if `DMA_CTRL_REUSE` is set or calls the driver’s `desc_free()` callback.
- Risks: most helpers require `vc->lock` to be held; misuse can corrupt list state or race callbacks; `vchan_get_all_descriptors()` also drains completed/terminated lists, so callers must understand teardown side effects.
- Study notes: this header contains most of the virtual-channel contract. The `.c` file mostly implements non-inline submission/callback plumbing around these rules.

## `sources/bpf-next/drivers/dma/xgene-dma.c`
Large platform DMAengine driver for APM X-Gene SoC DMA, centered on hardware TX/RX descriptor rings, XOR/PQ offload, and per-channel software descriptor queues.

- Purpose: exposes up to four hardware channels, primarily for RAID-style XOR/PQ offload, backed by a ring manager and two rings per channel.
- Important symbols/configuration: extensive register/ring macros; core structs `xgene_dma`, `xgene_dma_chan`, `xgene_dma_ring`, `xgene_dma_desc_sw`; capability gating via `is_pq_enabled()` and channel IDs `XGENE_DMA_XOR_CHANNEL` / `XGENE_DMA_PQ_CHANNEL`.
- Descriptor/ring model: software descriptors contain up to two 32-byte hardware descriptors (`desc1`, `desc2`) to support 64-byte hardware commands; TX requests are copied into a DMA-owned TX ring, while completions are consumed from a CPU-owned RX ring.
- Execution path: `xgene_dma_prep_xor()` / `xgene_dma_prep_pq()` build chains of software descriptors in `tx_list`; `xgene_dma_tx_submit()` splices them onto `ld_pending`; `xgene_chan_xfer_ld_pending()` pushes them into the TX ring subject to `max_outstanding`.
- Completion/error handling: per-channel RX IRQ disables the IRQ and schedules a tasklet; `xgene_dma_cleanup_descriptors()` polls RX ring entries, logs descriptor-level errors, updates pending counts, runs callbacks/dependencies, and frees or defers descriptors based on ACK state.
- Dependencies/integration: uses `dma_pool` for software descriptors, coherent allocations for ring memory, multiple MMIO regions, clock/ACPI/OF support, and one `dma_device` per hardware channel.
- Risks: error signaling is mostly log-based rather than surfaced as DMAengine failure status; queue management is custom and separate from `virt-dma`; ring/descriptor setup is highly hardware-specific and depends on exact empty-signature protocol in RX descriptors.
- Study notes: start from ring creation (`xgene_dma_create_chan_rings()`), then follow `ld_pending` -> TX ring -> RX ring -> cleanup/tasklet; the driver’s meaningful functionality is XOR/PQ, not generic memcpy/slave DMA.

## `sources/bpf-next/drivers/dma/xilinx/Makefile`
Kbuild fragment selecting Xilinx DMA driver objects.

- Purpose: compiles Xilinx DMA drivers conditionally by Kconfig symbol.
- Important symbols/configuration: `CONFIG_XILINX_DMA` builds `xilinx_dma.o`; `CONFIG_XILINX_XDMA` builds `xdma.o`; ZynqMP variants map to `zynqmp_dma.o` and `xilinx_dpdma.o`.
- Integration role: this file is the build-system entry for the Xilinx subdirectory; `xdma.c` and `xdma-regs.h` belong to the `CONFIG_XILINX_XDMA` path.
- Risks: none in logic terms, but feature visibility depends entirely on Kconfig selection.
- Study notes: useful mainly for confirming compilation unit names and feature boundaries.

## `sources/bpf-next/drivers/dma/xilinx/xdma-regs.h`
Register and descriptor ABI header for AMD/Xilinx XDMA PCIe DMA hardware.

- Purpose: defines host-visible register space, channel offsets, interrupt registers, and on-host descriptor format consumed by `xdma.c`.
- Important symbols/configuration: `XDMA_MAX_CHANNELS`, descriptor geometry (`XDMA_DESC_ADJACENT`, `XDMA_DESC_BLOCK_NUM`, `XDMA_DESC_BLEN_MAX`, `struct xdma_hw_desc`), channel control/status bits, SGDMA descriptor-pointer registers, and IRQ vector-table registers.
- Descriptor ABI: each hardware descriptor stores `control`, `bytes`, `src_addr`, `dst_addr`, `next_desc`; the control word encodes a magic constant, adjacent-descriptor count, and flags such as `STOPPED`/`COMPLETED`.
- Integration role: `xdma.c` uses these definitions to build descriptor blocks, validate available channels via `XDMA_CHAN_CHECK_TARGET()`, and drive channel/IRQ MMIO through regmap.
- Risks: descriptor control layout is hardware ABI and little-endian specific; several constants encode batching behavior, so arithmetic mistakes in adjacent-count handling can break chained transfers.
- Study notes: read alongside `xdma_alloc_desc()`, `xdma_link_*_desc_blocks()`, and ISR resume logic in `xdma.c`.

## `sources/bpf-next/drivers/dma/xilinx/xdma.c`
Platform DMAengine driver for AMD/Xilinx XDMA, using `virt-dma`, regmap MMIO, per-channel descriptor-block pools, and support for slave SG, cyclic, and interleaved transfers.

- Purpose: wraps XDMA H2C and C2H channels into a single `dma_device`, plus exports helper APIs to map/enable/disable user interrupts.
- Important symbols/configuration: `struct xdma_device`, `struct xdma_chan`, `struct xdma_desc`, `struct xdma_desc_block`; channel detection in `xdma_alloc_channels()`, descriptor allocation in `xdma_alloc_desc()`, start/stop via `xdma_xfer_start()` / `xdma_xfer_stop()`.
- Descriptor model: software descriptors own one or more DMA-pool-allocated descriptor blocks, each holding `XDMA_DESC_ADJACENT` hardware descriptors; SG transfers chain blocks with `xdma_link_sg_desc_blocks()`, cyclic transfers loop within one block via `xdma_link_cyclic_desc_blocks()`.
- Supported transfer modes: slave SG (`xdma_prep_device_sg()`), cyclic (`xdma_prep_dma_cyclic()`), and interleaved (`xdma_prep_interleaved_dma()`); channel direction is enforced against `xdma_chan->dir`.
- Completion path: `xdma_channel_isr()` reads clear-on-read status, checks errors, consumes `XDMA_CHAN_COMPLETED_DESC`, updates `completed_desc_num`, handles cyclic/interleaved repeat semantics, completes descriptors via `vchan_cookie_complete()` or `vchan_cyclic_callback()`, and restarts partial multi-block transfers.
- Dependencies/integration: relies on `virt-dma`, `regmap`, DMA pools, platform data (`struct xdma_platdata`, device map/filtering), and a PCI parent device for descriptor DMA allocations.
- Risks: `xdma_issue_pending()` ignores the return code from `xdma_xfer_start()`; `xdma_terminate_all()` marks the current descriptor complete before termination bookkeeping, which may blur stop vs success semantics; cyclic prep hard-limits period count to `XDMA_DESC_ADJACENT` and period size to `XDMA_DESC_BLEN_MAX`.
- Study notes: the driver has one `dma_device` spanning both H2C and C2H channels, filtered by `xdma_filter_fn()`; user IRQ helpers are separate from DMA request handling and operate on the same hardware interrupt vector space.
