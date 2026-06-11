## `sources/bpf-next/drivers/dma/ioat/dma.c`
- Purpose: core I/OAT runtime path for interrupts, ring submission, cleanup, timer recovery, and hardware reset/error handling for Intel PCI DMA channels.
- Important symbols/configuration: module params `completion_timeout` and `idle_timeout`; interrupt entrypoints `ioat_dma_do_interrupt*`; submission path `ioat_issue_pending`, `ioat_tx_submit_unlock`; ring management `ioat_alloc_ring`; recovery paths `ioat_cleanup`, `ioat_timer_event`, `ioat_eh`, `ioat_reset_hw`.
- Dependencies/integration/risk/study notes: depends on `dma.h`/`registers.h`/`hw.h`, PCI/MSI-X, dmaengine cookie/callback helpers, timers, tasklets, coherent DMA memory; integrates with `prep.c` producers and `init.c` setup; highest-risk areas are head/issued/tail concurrency, timer/tasklet ordering, hardware-version quirks, and multiple `BUG()/WARN()` assertions on unexpected completion/error state.

## `sources/bpf-next/drivers/dma/ioat/dma.h`
- Purpose: shared driver contract for I/OAT, defining device/channel/ring structures, state bits, inline MMIO helpers, ring accounting, and exported operation prototypes.
- Important symbols/configuration: `struct ioatdma_device`, `struct ioatdma_chan`, `struct ioat_ring_ent`, `struct ioat_sed_ent`; state bits like `IOAT_CHAN_DOWN`, `IOAT_RUN`, `IOAT_CHAN_ACTIVE`; ring helpers `ioat_ring_active/pending/space`; source-count conversion macros and `NULL_DESC_BUFFER_SIZE`.
- Dependencies/integration/risk/study notes: binds together `hw.h` descriptor layouts and `registers.h` offsets, and exposes prep/init/sysfs entrypoints; integration relies on correct lock discipline around `prep_lock`/`cleanup_lock`; study the ring invariants first, especially that one descriptor is intentionally kept free for resize safety.

## `sources/bpf-next/drivers/dma/ioat/hw.h`
- Purpose: hardware ABI header for Intel I/OAT descriptor formats and PCI device IDs.
- Important symbols/configuration: version constants `IOAT_VER_*`; descriptor structs for copy/XOR/PQ/PQ16 and super-extended descriptors; opcode fields such as `IOAT_OP_COPY`, `IOAT_OP_XOR`, `IOAT_OP_PQ_VAL_16S`; fixed descriptor size `IOAT_DESC_SZ`.
- Dependencies/integration/risk/study notes: consumed directly by `prep.c` and `dma.c` for raw descriptor programming and error decoding; integration is ABI-sensitive because bitfields/packing define what hardware fetches; risk is highest around extended and super-extended RAID descriptors where layout mistakes become silent hardware failures.

## `sources/bpf-next/drivers/dma/ioat/init.c`
- Purpose: module/bootstrap layer for I/OAT: PCI ID matching, capability detection, self-tests, interrupt selection, channel enumeration, dmaengine registration, and PCIe error/shutdown handling.
- Important symbols/configuration: `ioat_pci_tbl`; module params `ioat_dca_enabled`, `ioat_pending_level`, `ioat_interrupt_style`; probe stack `ioat_pci_probe` -> `ioat3_dma_probe` -> `ioat_probe`; self-tests `ioat_dma_self_test` and `ioat_xor_val_self_test`.
- Dependencies/integration/risk/study notes: depends on PCI, DCA, dmaengine registration, and helpers from `dma.c`/`prep.c`/`sysfs.c`; integrates hardware capability bits into dmaengine ops and allocates SED pools for RAID16; risks are strong model-specific branching, interrupt fallback complexity, and self-test gating that can disable the device during probe.

## `sources/bpf-next/drivers/dma/ioat/prep.c`
- Purpose: descriptor-construction layer for memcpy, interrupt, XOR, PQ, and validation transactions.
- Important symbols/configuration: source-index mapping tables; `ioat_dma_prep_memcpy_lock`, `ioat_prep_xor*`, `ioat_prep_pq*`, `ioat_prep_interrupt_lock`; SED allocation via `ioat3_alloc_sed`; CB3.2/CB3.3 completion-write workaround logic.
- Dependencies/integration/risk/study notes: tightly coupled to `hw.h` descriptor layouts and `dma.c` ring locking/submission; integrates dmaengine prep APIs with hardware descriptors left locked until `tx_submit`; risks are source-count corner cases, continuation flags, extended descriptor bookkeeping, and SED allocation failures leaving the caller with no prepared transaction.

## `sources/bpf-next/drivers/dma/ioat/registers.h`
- Purpose: MMIO and PCI register map plus bit definitions for I/OAT controller/channel programming.
- Important symbols/configuration: global offsets like `IOAT_DMA_CAP_OFFSET`, `IOAT_INTRCTRL_OFFSET`; channel registers like `IOAT_CHANCTRL_OFFSET`, `IOAT_CHANSTS_OFFSET`, `IOAT_CHANERR_OFFSET`; capability bits `IOAT_CAP_*`; error bits/masks `IOAT_CHANERR_*`.
- Dependencies/integration/risk/study notes: used everywhere in the I/OAT driver for raw register access and hardware feature gating; integration role is purely ABI/configuration; study notes are to correlate these constants with `dma.c` recovery paths and `init.c` capability pruning.

## `sources/bpf-next/drivers/dma/ioat/sysfs.c`
- Purpose: per-channel sysfs exposure for I/OAT capabilities, version, ring state, and interrupt coalescing.
- Important symbols/configuration: custom `ioat_sysfs_entry`; attributes `cap`, `version`, `ring_size`, `ring_active`, `intr_coalesce`; kobject lifecycle `ioat_kobject_add/del`; exported `ioat_ktype`.
- Dependencies/integration/risk/study notes: integrates with dmaengine channel devices and `init.c`/`dma.c` lifecycle; risk is mostly user-input handling and partial-init cleanup, with `intr_coalesce_store()` using a weak `sscanf()` check and `ring_size_show()` intentionally reporting usable ring size rather than raw allocation.

## `sources/bpf-next/drivers/dma/k3dma.c`
- Purpose: HiSilicon K3 DMA engine driver supporting memcpy, slave SG, and cyclic transfers using `virt-dma` over dynamically assigned physical channels.
- Important symbols/configuration: hardware register offsets `CX_*`/`INT_*`; software structures `k3_dma_dev`, `k3_dma_phy`, `k3_dma_chan`, `k3_dma_desc_sw`; scheduler/tasklet path `k3_dma_tasklet`; prep paths `k3_dma_prep_memcpy`, `k3_dma_prep_slave_sg`, `k3_dma_prep_dma_cyclic`.
- Dependencies/integration/risk/study notes: depends on DT properties (`dma-channels`, `dma-requests`, `dma-channel-mask`), clocks, platform IRQs, and `virt-dma`; integrates a virtual-channel queue onto a smaller pool of physical channels; risk centers on channel assignment races, residue reconstruction from current LLI/count registers, and pause/resume semantics when a virtual channel has not yet been bound.

## `sources/bpf-next/drivers/dma/lgm/Kconfig`
- Purpose: build-time enablement for Intel Lightning Mountain centralized DMA support.
- Important symbols/configuration: `CONFIG_INTEL_LDMA`; depends on `X86 || COMPILE_TEST`; selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.
- Dependencies/integration/risk/study notes: integrates the LGM driver into Kconfig only; study note is that this is a pure feature gate with no runtime logic.

## `sources/bpf-next/drivers/dma/lgm/Makefile`
- Purpose: build rule wiring `CONFIG_INTEL_LDMA` to `lgm-dma.o`.
- Important symbols/configuration: `obj-$(CONFIG_INTEL_LDMA) += lgm-dma.o`.
- Dependencies/integration/risk/study notes: integrates directly with kernel build selection; no visible runtime risk beyond the Kconfig dependency.

## `sources/bpf-next/drivers/dma/lgm/lgm-dma.c`
- Purpose: Intel Lightning Mountain DMA driver covering older v22 descriptor-managed mode and newer v3.x controller/channel-managed modes for slave DMA.
- Important symbols/configuration: large register/bitfield map (`DMA_CTRL`, `DMA_CCTRL`, `DMA_PCTRL`, IRQ bits); key objects `ldma_dev`, `ldma_chan`, `ldma_port`, `dw2_desc_sw`; init split `ldma_init_v22` vs v3.x paths; transfer path `ldma_prep_slave_sg`, `ldma_issue_pending`, `dma_interrupt`, `dma_work`.
- Dependencies/integration/risk/study notes: depends on platform resources, resets/clocks, OF DMA translation, and `virt-dma`; integrates instance-specific match data (`dma0`, `dma2tx`, `dma1rx`, etc.) into capability/config behavior; risks include substantial version-dependent branching, mixed interrupt/workqueue completion model, hardware-descriptor vs software-descriptor mode differences, and subtle configuration persistence across client-specific `of_dma` translations.

## `sources/bpf-next/drivers/dma/loongson/Kconfig`
- Purpose: build-time selection for three Loongson DMA controller drivers.
- Important symbols/configuration: `CONFIG_LOONGSON1_APB_DMA`, `CONFIG_LOONGSON2_APB_DMA`, `CONFIG_LOONGSON2_APB_CMC_DMA`; all select `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; architecture-gated by Loongson machine configs or `COMPILE_TEST`.
- Dependencies/integration/risk/study notes: integration is purely configuration/build; study note is that Loongson-2 has two distinct DMA implementations here, one single-channel APB DMA and one multi-channel chain DMA.

## `sources/bpf-next/drivers/dma/loongson/Makefile`
- Purpose: build rules for the Loongson DMA drivers.
- Important symbols/configuration: maps each Kconfig symbol to `loongson1-apb-dma.o`, `loongson2-apb-dma.o`, and `loongson2-apb-cmc-dma.o`.
- Dependencies/integration/risk/study notes: build-only integration file with no runtime behavior.

## `sources/bpf-next/drivers/dma/loongson/loongson1-apb-dma.c`
- Purpose: Loongson-1 APB DMA driver implementing slave SG and cyclic transfers with linked-list descriptors per channel.
- Important symbols/configuration: descriptor layout `ls1x_dma_lli`; software objects `ls1x_dma_desc`, `ls1x_dma_chan`, `ls1x_dma`; hardware operations `ls1x_dma_query/start/stop`; prep path `ls1x_dma_prep_lli`, `ls1x_dma_prep_slave_sg`, `ls1x_dma_prep_dma_cyclic`.
- Dependencies/integration/risk/study notes: depends on platform IRQs, DMA pools, OF DMA controller registration, and `virt-dma`; integrates per-channel IRQ handling with current-LLI query for pause/resume and residue; visible risks include the apparent typo `dmaenginem_async_device_register`, cyclic state stored on the channel rather than per descriptor, and error-path sensitivity around descriptor pool/allocation cleanup.

## `sources/bpf-next/drivers/dma/loongson/loongson2-apb-cmc-dma.c`
- Purpose: Loongson-2 chain multi-channel DMA driver for memory/device SG and cyclic transfers, with separate per-channel IRQ lines and both OF/ACPI DMA controller registration.
- Important symbols/configuration: channel register set `CCR/CNDTR/CPAR/CMAR`; descriptor type `loongson2_cmc_dma_desc` with embedded SG request array; core functions `loongson2_cmc_dma_start_transfer`, `loongson2_cmc_dma_handle_chan_done`, `loongson2_cmc_dma_tx_status`; match/config tables for `ls2k0300` and `ls2k3000`.
- Dependencies/integration/risk/study notes: depends on optional clock, OF or ACPI DMA routing, `virt-dma`, and per-channel platform IRQs; integrates controller-specific stream bits via OF args or ACPI filter setup; risks include stateful mutation of `lchan->chan_reg.ccr`, a leak path in `prep_slave_sg()` on early `set_xfer_param()` failure, and the apparent typo `dmaenginem_async_device_register`.

## `sources/bpf-next/drivers/dma/loongson/loongson2-apb-dma.c`
- Purpose: Loongson-2 single-channel APB DMA driver using chained hardware descriptors for slave SG and cyclic transfers.
- Important symbols/configuration: controller command bits in `LDMA_ORDER_ERG`; hardware descriptor `ls2x_dma_hw_desc`; software descriptor `ls2x_dma_desc`; transfer path `ls2x_dma_start_transfer`, `ls2x_dma_fill_desc`, `ls2x_dma_prep_*`; pause/resume via global command writes.
- Dependencies/integration/risk/study notes: depends on clock, OF DMA controller registration, a single IRQ, DMA pools, and `virt-dma`; integrates one virtual channel onto one hardware engine; visible risks are the apparent typo `dmaenginem_async_device_register`, questionable validity check in `ls2x_dmac_detect_burst()`, and global start/stop writes that assume only one in-flight hardware context.

## `sources/bpf-next/drivers/dma/lpc18xx-dmamux.c`
- Purpose: DMA router for LPC18xx/43xx, programming a syscon-backed mux before forwarding requests to a downstream DMA master.
- Important symbols/configuration: CREG offset `LPC18XX_CREG_DMAMUX`; routing data `lpc18xx_dmamux_data`; reserve/free callbacks `lpc18xx_dmamux_reserve` and `lpc18xx_dmamux_free`; OF router registration via `of_dma_router_register`.
- Dependencies/integration/risk/study notes: depends on syscon/regmap and a `dma-masters` phandle; integration rewrites the incoming OF DMA args from three cells to the downstream master’s two-cell form; risk is low but concurrency around `busy` state is central since one mux slot can only back one active route.

## `sources/bpf-next/drivers/dma/lpc32xx-dmamux.c`
- Purpose: DMA router for LPC32xx, selecting between alternate request-signal sources by toggling syscon bits and then forwarding to a DMA master.
- Important symbols/configuration: static mux table `lpc32xx_muxes[]` with signal numbers and control bits; reserve/release hooks `lpc32xx_dmamux_reserve` and `lpc32xx_dmamux_release`; syscon register offsets `LPC32XX_SSP_CLK_CTRL` and `LPC32XX_I2S_CLK_CTRL`.
- Dependencies/integration/risk/study notes: depends on parent syscon regmap and OF DMA router registration; integrates by validating a 3-cell request, programming one mux bit, then reducing args for the master DMA; visible risk is mostly diagnostic quality, with debug/error messages using `name_sel1` in both ternary branches so routed-source reporting is misleading.
