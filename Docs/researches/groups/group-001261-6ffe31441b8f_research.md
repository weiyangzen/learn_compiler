## `sources/bpf-next/drivers/dma/dmatest.c`
- DMA-engine self-test module that allocates per-channel kernel threads and exercises `DMA_MEMCPY`, `DMA_MEMSET`, `DMA_XOR`, and `DMA_PQ` paths with randomized or fixed offsets/lengths, then optionally verifies byte patterns.
- Key state is split between module params, `struct dmatest_params`, global `test_info`, per-channel `struct dmatest_chan`, and per-thread `struct dmatest_thread`; custom `module_param_cb()` handlers (`run`, `channel`, `wait`, `test_list`) make sysfs writes actively create/start/stop test threads.
- Integration depends on generic dmaengine APIs (`dma_request_channel`, `device_prep_*`, `dma_async_issue_pending`, `dmaengine_unmap_put`, `dmaengine_terminate_sync`) and on device capability/alignment fields such as `copy_align`, `fill_align`, `xor_align`, `pq_align`, `max_xor`, and `dma_maxpq()`.
- Main risks are concurrency and teardown edge cases: callbacks can arrive after thread cleanup (`dmatest_callback()` warns about possible corruption), `info->params.polled` is mutated while channels are added, and misconfiguration around alignment/transfer size/channel filtering causes early failure paths that the `run`/`channel` param logic must preserve.

## `sources/bpf-next/drivers/dma/dw-axi-dmac/Makefile`
- Build glue: enables `dw-axi-dmac-platform.o` when `CONFIG_DW_AXI_DMAC` is set.
- No logic here, but it marks the AXI DMAC implementation as a single-object platform driver rather than splitting transport/core objects.
- Study note: useful for understanding link boundaries; almost all implementation details therefore live in `dw-axi-dmac-platform.c` plus the private header.

## `sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac-platform.c`
- Full platform driver for Synopsys DesignWare AXI DMAC: probes MMIO/IRQs/clocks/resets, parses firmware properties, builds `virt-dma` channels, prepares HW LLIs for memcpy/slave SG/cyclic transfers, and handles runtime PM plus interrupt-driven completion.
- Important symbols include low-level register helpers (`axi_dma_iowrite*`, `axi_chan_iowrite*`), descriptor lifecycle (`axi_desc_alloc/get/put`), transfer preparation (`dw_axi_dma_set_hw_desc`, `dma_chan_prep_dma_memcpy`, `dw_axi_dma_chan_prep_slave_sg`, `dw_axi_dma_chan_prep_cyclic`), and runtime control (`dma_chan_issue_pending`, `dma_chan_pause/resume/terminate_all`, `dw_axi_dma_interrupt`).
- Dependencies: private register/layout constants from `dw-axi-dmac.h`, `virt-dma`, dmaengine core, OF DMA xlate, PM runtime/clocks/resets, and firmware properties like `dma-channels`, `snps,dma-masters`, `snps,data-width`, `snps,block-size`, `snps,priority`, `snps,axi-max-burst-len`.
- Integration role is a provider-facing DMA controller: it registers a `dma_device`, optionally exposes `of_dma_controller_register`, and adapts multiple IP variants through match-data flags (`HAS_APB_REGS`, `HAS_RESETS`, `USE_CFG2`, `ARG0_AS_CHAN`).
- Risks/study notes: descriptor accounting is manual and errors in LLP chaining or `completed_blocks` math directly affect residue/cyclic callbacks; several code paths depend on channel-count-specific register maps and 16+ channel bit packing, so variant-specific regressions are likely there.

## `sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac.h`
- Private ABI/header for the AXI DMAC driver: defines hardware limits, driver-private structs, register offsets, bit fields, interrupt enums, and small casting helpers used by the platform file.
- Core data structures are `dw_axi_dma_hcfg`, `axi_dma_chan`, `dw_axi_dma`, `axi_dma_chip`, the packed on-wire `axi_dma_lli`, and software descriptor wrappers `axi_dma_hw_desc` / `axi_dma_desc`.
- Integration detail: this header is the contract between probe/transfer code and the hardware layout, especially for register programming (`DMAC_CHEN`, `CH_CTL_*`, `CH_CFG*`) and endian-safe LLI formatting.
- Risk: almost every numeric encoding is here; wrong interpretation of width/burst/interrupt constants would silently corrupt transfers, and the packed LLI layout is binary-tooling-relevant because hardware DMA fetches it directly.

## `sources/bpf-next/drivers/dma/dw-edma/Kconfig`
- Introduces `DW_EDMA` and `DW_EDMA_PCIE` Kconfig entries for Synopsys DesignWare eDMA support, gated by `PCI && PCI_MSI`.
- `DW_EDMA` selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `DW_EDMA_PCIE` is a glue layer on top of the core.
- Study note: the dependency on PCI/MSI is important because this subtree is not a generic platform-only eDMA implementation in the visible code; the PCIe front-end is the expected deployment path here.

## `sources/bpf-next/drivers/dma/dw-edma/Makefile`
- Build graph for the eDMA subtree: `dw-edma.o` always includes `dw-edma-core.o`, `dw-edma-v0-core.o`, and `dw-hdma-v0-core.o`, with debugfs objects conditionally added under `CONFIG_DEBUG_FS`; `dw-edma-pcie.o` is built separately for `CONFIG_DW_EDMA_PCIE`.
- Integration implication: core abstraction is shared across both eDMA v0 and HDMA v0 register models, and debugfs is deliberately optional.
- Study note: seeing both `dw-edma-v0-*` and `dw-hdma-v0-*` compiled into the same core explains the runtime `mf` dispatch in later files.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.c`
- Central controller-independent eDMA layer built on `virt-dma`: manages descriptors/chunks/bursts, validates direction semantics, translates scatter-gather/cyclic/interleaved requests into chunked LL submissions, distributes IRQs, and bridges to hardware-specific `core_ops`.
- Important pieces are descriptor alloc/free (`dw_edma_alloc_desc/chunk/burst`), request state machine (`request`, `status`, `configured`, `non_ll`), transfer entrypoints (`dw_edma_device_prep_*`), completion/abort handlers, and interrupt-emulation support via an allocated virtual IRQ plus `ack_emulated_irq`.
- Dependencies: `dw-edma-core.h` contracts, `dw-edma-v0-core` / `dw-hdma-v0-core` registration, dmaengine/virt-dma, MSI data from the platform layer, and `chip->ops` callbacks for IRQ vector and PCI address translation.
- Integration role: this is the reusable engine backend that `dw-edma-pcie.c` instantiates; hardware-specific files only implement register-level operations and debugfs.
- Risks/study notes: list ownership is subtle because descriptors are progressively consumed chunk-by-chunk; pause/stop semantics are request-based rather than immediately hardware-synchronous, and non-LL HDMA mode changes chunking assumptions (`bursts_max = 1`), which is easy to miss when tracing behavior.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.h`
- Shared private header for the eDMA family, defining the software object model and the hardware abstraction table `struct dw_edma_core_ops`.
- Key concepts are hierarchical transfer objects (`burst` -> `chunk` -> `desc`), channel state enums (`request`, `status`, `dir`, `xfer_type`), IRQ bookkeeping, and inline wrappers around `core_ops` dispatch.
- Integration role: it decouples controller-agnostic queueing in `dw-edma-core.c` from register-model-specific implementations in `dw-edma-v0-core.c` and `dw-hdma-v0-core.c`.
- Risk: `EDMA_LL_SZ` and the region/chunk sizing logic are effectively ABI to the hardware LL memory layout; mismatches here affect both DMA correctness and debugability.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-pcie.c`
- PCIe glue driver that discovers register/LL/data BAR mappings, MSI vectors, channel counts, and map format from hardcoded defaults plus vendor-specific extended capabilities, then instantiates the generic eDMA core.
- Key symbols are the preset layout tables (`snps_edda_data`, `xilinx_mdb_data`), VSEC parsers for Synopsys/Xilinx, BAR-to-region population, platform ops (`irq_vector`, `pci_address`), and `dw_edma_pcie_probe/remove`.
- Dependencies: PCI core, `linux/dma/edma.h` types, the generic `dw_edma_probe/remove` exported by `dw-edma-core.c`, and vendor/device ID matching.
- Integration role: converts PCI-discovered resources into a populated `struct dw_edma_chip` with LL/data regions for each channel, including special HDMA non-LL fallback when Xilinx device-memory offset is unavailable.
- Risks/study notes: this file is heavily hardware-layout dependent; VSEC parsing or BAR-offset mistakes produce valid-looking probes with unusable DMA, and the Xilinx path has a major mode switch (`non_ll`) that changes downstream core behavior.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.c`
- Register-model implementation for eDMA v0 / HDMA-compatible-unroll modes: programs global/channel registers, builds LL entries in memory or MMIO space, handles legacy viewported vs unrolled register access, services done/abort interrupts, and exposes debugfs/emulated-IRQ hooks.
- Important symbols are the register access macros, `dw_edma_v0_core_handle_int`, `dw_edma_v0_core_start`, `dw_edma_v0_core_ch_config`, and the control-bit encoding for linked-list entries (`CB`, `TCB`, `LLP`, `LIE`, `RIE`, `CCS`, `LLE`).
- Dependencies: `dw-edma-core.h`, `dw-edma-v0-regs.h`, `dw-edma-v0-debugfs.h`, and the map-format field `chip->mf` to choose legacy viewport versus unrolled register access.
- Integration role: plugs into `dw->core` and supplies all hardware actions for v0-class devices, including the interrupt-emulation deassert sequence and doorbell-register offset.
- Risks/study notes: legacy viewport access is serialized with `raw_spinlock_t`, so performance and correctness both depend on not bypassing these helpers; remote-mode LL writes rely on a dummy read for ordering, which is a subtle PCIe visibility assumption.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.h`
- Minimal declaration header exporting `dw_edma_v0_core_register()`.
- Integration note: keeps the core registration boundary narrow; all other v0 internals remain private to the implementation files.
- Study note: this makes the runtime dispatch explicit from `dw-edma-core.c`.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-debugfs.c`
- Debugfs exposure for eDMA v0 registers, including global write/read register groups and per-channel context registers, with special handling for legacy viewported access.
- Important helpers are `dw_edma_debugfs_u32_get`, `dw_edma_debugfs_create_x32`, and the directory builders for global/per-channel register trees.
- Dependencies: debugfs, `dw-edma-v0-regs.h`, `dw-edma-core.h`, and the `dma.dbg_dev_root` published by dmaengine core.
- Risk/study note: this is read-only instrumentation, but it mirrors the same legacy viewport locking constraints as the runtime path; if register definitions drift, debugfs can mislead debugging even when the fast path still works.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-debugfs.h`
- Tiny debugfs wrapper header that exposes `dw_edma_v0_debugfs_on()` under `CONFIG_DEBUG_FS` and compiles to a stub otherwise.
- Integration role: lets the core unconditionally call a helper without carrying debugfs ifdefs through runtime code.
- Study note: standard kernel pattern; no logic beyond build-time feature isolation.

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-regs.h`
- Binary/register layout header for eDMA v0: defines masks, packed register structs for global/channel/legacy/unrolled modes, and packed LL/LLP entry formats consumed by hardware.
- Important content includes `struct dw_edma_v0_regs`, `struct dw_edma_v0_ch_regs`, `struct dw_edma_v0_lli`, and mask fields for interrupt status, viewport selection, channel count, and MSI data packing.
- Integration role: this is the authoritative memory map used by both runtime programming and debugfs, so it is directly ABI-relevant to MMIO and LL memory.
- Risk: packed register structs and comment offsets must stay exact; any compiler/layout mismatch or stale offset comment complicates hardware bring-up and crash forensics.

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-core.c`
- Hardware-ops implementation for HDMA v0, analogous to the eDMA v0 file but with a different register model and explicit support for both linked-list and non-linked-list transfer starts.
- Key functions are `dw_hdma_v0_core_handle_int`, `dw_hdma_v0_core_ll_start`, `dw_hdma_v0_core_non_ll_start`, `dw_hdma_v0_core_ch_config`, and `dw_hdma_v0_core_start` which branches on `chan->non_ll`.
- Dependencies: `dw-edma-core.h`, `dw-hdma-v0-regs.h`, `dw-hdma-v0-debugfs.h`; it is selected when the PCIe layer reports `EDMA_MF_HDMA_NATIVE`.
- Integration role: supplies the `core_ops` backend for HDMA-native hardware, including a simpler per-channel interrupt model than eDMA v0.
- Risks/study notes: non-LL mode is materially different from LL mode and only handles one burst from the current chunk; completion semantics therefore depend on the generic core chunking logic being consistent with that restriction.

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-core.h`
- Minimal registration header exporting `dw_hdma_v0_core_register()`.
- Integration note: mirrors the eDMA v0 header; the generic core only needs a registration symbol.
- Study note: useful signpost that HDMA is a peer backend, not a separate driver stack.

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-debugfs.c`
- Debugfs implementation for HDMA v0, exposing per-channel write/read register files without the legacy viewport complexity of eDMA v0.
- Key helpers are `dw_hdma_debugfs_u32_get`, `dw_hdma_debugfs_regs_ch`, and the directory builders for write/read channel trees.
- Dependencies: debugfs, `dw-hdma-v0-regs.h`, `dw-edma-core.h`.
- Risk/study note: this instrumentation is straightforward, but because HDMA debugfs is channel-only, it omits any global register visibility that might matter when debugging IRQ routing or global enable state.

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-debugfs.h`
- Stub/real declaration wrapper for `dw_hdma_v0_debugfs_on()` behind `CONFIG_DEBUG_FS`.
- Integration role is purely build hygiene.
- Study note: same pattern as the eDMA v0 debugfs header.

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-regs.h`
- Register and LL layout header for HDMA v0: defines per-channel register block, interrupt/control bits, and the packed LL/LLP structures used by the HDMA backend.
- Important constants include stop/abort interrupt enable/mask bits, linked-list enable, consumer-cycle bits, and doorbell start semantics.
- Integration role: direct MMIO/descriptor ABI for `dw-hdma-v0-core.c` and its debugfs file.
- Risk: HDMA uses a different per-channel status/interrupt model from eDMA v0; confusing these headers would break both completion handling and non-LL startup.

## `sources/bpf-next/drivers/dma/dw/Kconfig`
- Kconfig for the older DesignWare AHB DMAC family and related wrappers: hidden `DW_DMAC_CORE`, user-visible platform `DW_DMAC`, PCI `DW_DMAC_PCI`, and Renesas `RZN1_DMAMUX`.
- `DW_DMAC_CORE` selects `DMA_ENGINE`; the platform/PCI front-ends both select the core.
- Study note: unlike the eDMA subtree, this family supports both platform and PCI enumeration and also serves as a dependency for a front-end DMAMUX driver.

## `sources/bpf-next/drivers/dma/dw/Makefile`
- Build composition for the AHB DMAC family: `dw_dmac_core.o` from `core.o`, `dw.o`, `idma32.o`, plus optional `acpi.o`; separate front-ends for platform (`platform.o`, optional `of.o`), PCI (`pci.o`), and `rzn1-dmamux`.
- Integration role: shows that `core.o` is generic engine logic while `dw.o` and `idma32.o` provide controller-specific operations.
- Study note: useful map when tracing exported probe/remove helpers versus bus glue.

## `sources/bpf-next/drivers/dma/dw/acpi.c`
- ACPI DMA-controller registration helper for the AHB DMAC family, providing an ACPI filter that converts `acpi_dma_spec` into `struct dw_dma_slave` parameters and delegates matching to `dw_dma_filter()`.
- Key functions are `dw_dma_acpi_controller_register()` and `_free()`, guarded by `has_acpi_companion()`.
- Dependencies: ACPI DMA helpers plus driver-private `dw_dma_chip_pdata` from `internal.h` for default master indices.
- Integration role: optional discovery path layered on top of platform/PCI probes; it exposes the already-registered dmaengine device to ACPI clients.

## `sources/bpf-next/drivers/dma/dw/core.c`
- Main generic runtime for Synopsys DesignWare AHB DMAC: descriptor pool management, software and hardware LLP submission, IRQ/tasklet completion path, slave and memcpy descriptor preparation, residue reporting, pause/resume/terminate, and device registration.
- Important symbols include `struct dw_desc` lifecycle helpers, `dwc_dostart()` for hard/soft LLP start, `dwc_scan_descriptors()` for residue/completion tracking, `dw_dma_interrupt()` + tasklet, `dwc_prep_dma_memcpy()`, `dwc_prep_slave_sg()`, and `do_dma_probe()/remove()`.
- Dependencies: `internal.h`, controller-specific ops filled by `dw.c` or `idma32.c`, dmaengine core, consistent descriptor DMA pool, and MMIO register helpers from private headers not shown here.
- Integration role: this is the shared engine implementation used by both platform and PCI front-ends, with controller-specific behavior injected via function pointers on `struct dw_dma`.
- Risks/study notes: soft LLP emulation is subtle and depends on interrupts to advance blocks; descriptor residue logic mixes IRQ status, LLP pointer matching, and per-block byte conversion, so bugs here would show up as wrong completions or stuck channels rather than obvious build failures.

## `sources/bpf-next/drivers/dma/dw/dw.c`
- Controller-ops implementation for the standard DW AHB DMAC variant: fills channel config, suspend/resume semantics, bytes/block conversion, CTL_LO composition, naming, and enable/disable wrappers before calling the generic `do_dma_probe()`.
- Key functions are `dw_dma_initialize_chan`, `dw_dma_prepare_ctllo`, `dw_dma_bytes2block`, and `dw_dma_probe/remove`.
- Dependencies: `internal.h` and the generic engine in `core.c`.
- Integration role: acts as the normal backend for `dw_dma_chip_pdata`, while keeping the shared queueing/IRQ logic in `core.c`.
- Study note: most hardware-policy decisions for normal DW DMAC live here, especially handshake polarity, FIFO mode, and master/burst encoding.

## `sources/bpf-next/drivers/dma/dw/idma32.c`
- Alternate controller-ops backend for Intel iDMA32/xbar variants, overriding initialization, suspend/resume, bytes/block math, maxburst encoding, device naming, and FIFO partition programming.
- Important symbols are xbar/MMIO helper offsets, `idma32_initialize_chan_xbar()` vs `_generic()`, `idma32_fifo_partition()`, and `idma32_dma_probe/remove()`.
- Dependencies: same generic `core.c` engine, plus `internal.h` quirk/platform data and PCI device topology when crossbar mode is used (`chan.slave` may need to be a PCI device).
- Integration role: plugs into the same generic runtime but adapts semantics where iDMA32 treats block size as raw bytes and has extra sideband configuration registers.
- Risks/study notes: this backend changes transfer-size arithmetic and channel initialization materially; reusing generic DW assumptions here would be incorrect, especially around FIFO draining and XBAR device-function routing.

## `sources/bpf-next/drivers/dma/dw/internal.h`
- Private umbrella header tying the DW AHB DMAC family together: forward declarations, helper prototypes, ACPI/OF registration stubs, and prebuilt `dw_dma_chip_pdata` presets for normal DW, iDMA32, and XBAR variants.
- Important configuration objects are `dw_dma_chip_pdata`, `dw_dma_chip_pdata`, `idma32_chip_pdata`, and `xbar_chip_pdata`, each selecting probe/remove callbacks plus default master indices and platform data.
- Integration role: shared contract between generic core, bus glue, and backend-op implementations.
- Study note: this file is the best high-level map of which variants exist and which backend each bus driver will pick.

## `sources/bpf-next/drivers/dma/dw/of.c`
- Device-tree parsing and OF DMA-controller registration for the DW AHB DMAC family.
- Key functions are `dw_dma_parse_dt()` for platform-data synthesis and `dw_dma_of_xlate()` for converting phandle args into `struct dw_dma_slave` plus a requested slave channel.
- Dependencies: OF core, OF DMA helpers, `internal.h`, and `dw_dma_filter()` from the generic engine.
- Integration role: lets platform probe remain generic while still accepting DT-specific master/channel/burst/protection settings.
- Risks/study notes: DT argument validation is strict and uses controller limits; parsing supports both deprecated `data_width` and newer `data-width`, so device-tree compatibility behavior matters here.

## `sources/bpf-next/drivers/dma/dw/pci.c`
- PCI front-end for the AHB DMAC family: enables the device, maps BAR0, sets the DMA mask, clones per-device preset data, invokes the selected backend probe, and registers ACPI DMA-controller support.
- Important symbols are `dw_pci_probe/remove`, the PCI ID table mapping Intel devices to either `dw_dma_chip_pdata`, `idma32_chip_pdata`, or `xbar_chip_pdata`, and sleep PM hooks that call `do_dw_dma_disable/enable`.
- Dependencies: PCI core plus `internal.h` variant presets and exported helpers from the generic runtime.
- Integration role: this is the enumeration layer that decides which backend-op set is active for a given PCI ID.
- Study note: variant selection is entirely table-driven here; if behavior differs across Intel SKUs, this file is where that fork starts.

## `sources/bpf-next/drivers/dma/dw/platform.c`
- Platform front-end for the AHB DMAC family: matches OF/ACPI/platform data, maps resources, acquires the optional `hclk`, enables runtime PM, invokes the chosen backend probe, and registers OF/ACPI DMA-controller translation hooks.
- Important functions are `dw_probe/remove/shutdown`, plus system sleep callbacks that disable/enable DMA around clock gating.
- Dependencies: `internal.h`, optional DT parsing via `dw_dma_parse_dt()`, optional ACPI/OF controller registration, runtime PM, and clocks.
- Integration role: bus glue for SoC-integrated DW DMAC deployments; it supplies `struct dw_dma_chip` and lifecycle management around the shared core.
- Risks/study notes: shutdown/suspend deliberately force PM get/put around disable because some platforms power DMA off unpredictably; that is a clue that ordering bugs here can be platform-specific and hard to reproduce.
