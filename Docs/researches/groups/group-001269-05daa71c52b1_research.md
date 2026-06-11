## `sources/bpf-next/drivers/dma/qcom/gpi.c`
- Purpose: Qualcomm GPI DMAEngine slave driver for paired TX/RX channels per GPII instance, with explicit hardware ring management for TRE submission and event-ring completion handling.
- Important symbols/configuration: large register/mask block for channel/event context programming; `struct gpi_ring`, `struct gchan`, `struct gpii`, `struct gpi_dev`, `struct gpi_desc`; PM/channel/event state enums; `gpi_cmd_info[]` maps software commands to opcodes and expected resulting states.
- Dependencies: Linux DMAEngine/virt-dma, DT DMA translation, coherent DMA allocation, IRQ/tasklet infrastructure, Qualcomm peripheral config structs from `<linux/dma/qcom-gpi-dma.h>` and protocol IDs from `<dt-bindings/dma/qcom-gpi.h>`.
- Integration role: `gpi_probe()` creates one DMAEngine device spanning multiple GPII instances; `gpi_of_dma_xlate()` binds DT clients by `(chid, seid, protocol)`; `device_config` stores protocol-specific config blobs; `device_prep_slave_sg` emits SPI/I2C TREs; `issue_pending` pushes TREs into per-channel rings; IRQ/tasklet path consumes event ring and completes `virt-dma` descriptors.
- Risks: channel pair coupling is strong (`gpi_ch_init()`, terminate/pause/resume often operate across both channels); event processing depends on PM state/ring pointers staying synchronized; several paths overwrite software state after commands that do not update hardware state (`DEALLOC` cases), so recovery correctness is state-machine sensitive; only single-SG transfers are supported.
- Study notes: SPI and I2C are encoded as 1-3 TRE sequences (`CONFIG0`, `GO`, `DMA/IMMEDIATE_DMA`); event ring ownership is inverted from transfer ring use, with software recycling EV elements after hardware writes them; `ieob_set` alters completion semantics for duplex/fragmented transfers; compatibles carry EE base offset in `.data`.

## `sources/bpf-next/drivers/dma/qcom/hidma.c`
- Purpose: Qualcomm HIDMA DMAEngine front-end exposing memcpy/memset channels over a lower-level HIDMA ring/IRQ engine.
- Important symbols/configuration: module param `nr_desc_prm`; `enum hidma_cap` gates MSI and identity register layout; descriptor state lives in `struct hidma_desc` lists `free/prepared/queued/active/completed`; runtime PM autosuspend timeout is `2000 ms`.
- Dependencies: `hidma.h` low-level API (`hidma_ll_*`), DMAEngine cookie/callback helpers, ACPI/device properties, runtime PM, optional generic MSI.
- Integration role: `hidma_probe()` maps TRCA/EVCA windows, initializes low-level engine, creates a single DMAEngine channel with memcpy/memset capabilities, optionally installs MSI IRQs, and exposes debugfs/sysfs helpers. Submit path is `prep -> tx_submit -> issue_pending -> hidma_ll_queue_request/start`; completion returns through low-level callbacks into `hidma_callback()` and `hidma_process_completed()`.
- Risks: only one channel is initialized in this file despite hardware descriptor pools being multi-entry; PM references are taken per submitted/running descriptor, so imbalance bugs would be costly; terminate/pause/resume rely on low-level disable/enable semantics and may still allow an in-flight completion.
- Study notes: success vs failure is tracked with `last_success` plus cookie wraparound logic (`hidma_txn_is_success()`), because `dma_cookie_status()` alone cannot distinguish aborted-complete cookies; MSI setup writes the MSI message into EVCA registers through `hidma_write_msi_msg()`.

## `sources/bpf-next/drivers/dma/qcom/hidma.h`
- Purpose: shared ABI/internal header for HIDMA channel driver, low-level engine, and debug helpers.
- Important symbols/configuration: TRE layout constants (`HIDMA_TRE_*_IDX`, `HIDMA_TRE_SIZE`), transaction types `HIDMA_TRE_MEMCPY`/`MEMSET`, and core structs `hidma_tre`, `hidma_lldev`, `hidma_desc`, `hidma_chan`, `hidma_dev`.
- Dependencies: DMAEngine types, IRQ types, KFIFO, low-level register programming performed in `hidma_ll.c`.
- Integration role: `hidma_tre` is the software shadow of one hardware TRE plus callback metadata; `hidma_lldev` owns coherent TRE/EVRE rings, pending-TRE tracking, and completion handoff FIFO; `hidma_dev` wraps DMAEngine-facing state plus debug/sysfs hooks.
- Risks: this header exposes many mutable fields across files, so invariants are implicit rather than type-enforced; `tre_local` stores one extra word beyond nominal TRE size, suggesting alignment/slack handling that callers must preserve.
- Study notes: nearly all cross-file contracts are function-based (`hidma_ll_request`, `hidma_ll_setup`, IRQ handlers, cleanup/debug entry points), so this header is the key map for the HIDMA subsystem split.

## `sources/bpf-next/drivers/dma/qcom/hidma_dbg.c`
- Purpose: debugfs diagnostics for HIDMA virtual channel and low-level device state.
- Important symbols/configuration: `hidma_ll_chstats()` dumps one TRE shadow plus decoded src/dst/len; `hidma_ll_devstats()` dumps ring pointers/state; `hidma_debug_init()` creates a per-device debugfs directory with per-channel `stats` files and a top-level `stats`.
- Dependencies: debugfs, seq_file helpers via `DEFINE_SHOW_ATTRIBUTE`, runtime PM, internal `hidma.h` structs.
- Integration role: complements `hidma.c` by letting operators inspect queued/active/completed descriptors and low-level ring bookkeeping without touching hardware registers directly elsewhere.
- Risks: uses runtime PM during seq_file reads, so stalled PM transitions will affect observability; debug output includes raw kernel pointers and DMA addresses, appropriate for debugfs but sensitive.
- Study notes: per-channel directories are named dynamically from current DMAEngine channel list order, not hardware channel IDs.

## `sources/bpf-next/drivers/dma/qcom/hidma_ll.c`
- Purpose: HIDMA low-level hardware engine handling ring allocation, channel enable/disable/reset, TRE submission, EVRE consumption, and IRQ servicing.
- Important symbols/configuration: TRCA/EVCA register offsets, EVRE decoding bits, channel command/state enums, `ENABLE_IRQS`, `HIDMA_INCREMENT_ITERATOR`, error mask `HIDMA_ERR_INT_MASK`.
- Dependencies: coherent DMA allocation, polling helpers (`readl_poll_timeout`), KFIFO handoff queue, tasklets, and the shared structs/functions declared in `hidma.h`.
- Integration role: this is the hardware contract beneath `hidma.c`; it allocates aligned TRE/EVRE rings, translates high-level memcpy/memset requests into ring entries, tracks pending TREs by ring index, and reports completion/error back through callbacks and DMA status.
- Risks: completion bookkeeping depends on strict ordering between `pending_tre_list`, `tre_processed_off`, and EVRE arrival; error IRQs disable the engine globally and force-complete all pending TREs as failures; `hidma_ll_request()` immediately invokes the callback if non-NULL, which is unusual and worth tracing when following lifecycle.
- Study notes: interrupt commentary explicitly documents why relaxed MMIO access is considered safe on this hardware; `hidma_ll_setup()` is both initial bring-up and error-recovery path.

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt.c`
- Purpose: management/configuration driver for HIDMA hardware-wide QoS and transaction tuning, separate from the per-channel DMAEngine driver.
- Important symbols/configuration: module params for max burst sizes and max outstanding transactions; register offsets for QoS/config/version/reset timeout; validation in `hidma_mgmt_setup()` enforces power-of-two burst sizes 128..1024 and channel weight/priority ranges.
- Dependencies: ACPI/device properties, runtime PM, shared management header/API in `hidma_mgmt.h`.
- Integration role: `hidma_mgmt_probe()` reads platform defaults, optionally overrides them from module params, programs controller-wide knobs, starts hardware by setting `HIDMA_CFG_OFFSET`, and creates sysfs control surface via `hidma_mgmt_init_sys()`.
- Risks: sysfs and module-parameter overrides mutate live hardware by calling `hidma_mgmt_setup()` directly; there is no visible rollback for the final `HIDMA_CFG_OFFSET` enable if later sysfs init fails.
- Study notes: this file is not a DMAEngine provider; it exists to program the shared engine around the actual data-mover channels handled by `hidma.c`.

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt.h`
- Purpose: common state and exported setup/sysfs entry points for the HIDMA management driver.
- Important symbols/configuration: `struct hidma_mgmt_dev` stores burst/transaction/QoS settings, decoded HW version, per-channel priority/weight arrays, register mapping, and channel sysfs roots.
- Dependencies: used by `hidma_mgmt.c` and `hidma_mgmt_sys.c`.
- Integration role: acts as the shared mutable configuration object passed into `hidma_mgmt_setup()` and sysfs helpers.
- Risks: direct field mutation is the sysfs update mechanism, so callers rely on `hidma_mgmt_setup()` for validation and rollback.
- Study notes: the header is intentionally small; most semantics live in the implementation files.

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt_sys.c`
- Purpose: sysfs layer for reading and modifying HIDMA management parameters globally and per channel.
- Important symbols/configuration: macro-generated get/set accessors for scalar fields; per-channel custom setters for `priority` and `weight`; root attributes plus `chanops/chanN/{priority,weight}` hierarchy.
- Dependencies: sysfs/kobject APIs, management setup API in `hidma_mgmt.h`.
- Integration role: every write path updates the in-memory field, calls `hidma_mgmt_setup()` to reprogram hardware, and rolls back on error; probe-side `hidma_mgmt_init_sys()` constructs the visible control tree.
- Risks: no teardown path is visible for created kobjects/files, so lifecycle relies on device-managed cleanup and kobject parent destruction; attribute dispatch is string-compare based.
- Study notes: writable scalar attributes in `hidma_mgmt_files[]` are currently all exported read-only (`S_IRUGO`), while per-channel `priority`/`weight` are writable.

## `sources/bpf-next/drivers/dma/qcom/qcom_adm.c`
- Purpose: Qualcomm ADM DMAEngine slave driver using command-list descriptors for flow-controlled and non-flow-controlled peripheral transfers.
- Important symbols/configuration: extensive ADM register macros; hardware descriptor structs `adm_desc_hw_box` and `adm_desc_hw_single`; runtime descriptor wrapper `adm_async_desc`; per-channel state in `adm_chan`.
- Dependencies: DMAEngine/virt-dma, DT DMA translation, clocks/resets, Qualcomm ADM peripheral config (`<linux/dma/qcom_adm.h>`).
- Integration role: `adm_dma_probe()` resets/configures the controller, creates 16 virtual channels, registers a DT DMA controller, and uses `adm_prep_slave_sg()` to build a DMA-mapped command pointer list consumed by hardware. IRQ handler reads per-channel result registers, completes current descriptor, and starts the next.
- Risks: visible macro issue `ADM_CI_OFFS(ci) (ADM_CHAN_OFF(ci))` references an undefined macro name, which looks compile-breaking in this file as shown; `common.directions = BIT(DMA_DEV_TO_MEM | DMA_MEM_TO_DEV)` appears to collapse two directions into one bit instead of OR-ing two bits; residue reporting only distinguishes “queued full length” vs “in progress 0”.
- Study notes: flow-controlled transfers use box descriptors chunked by burst/row limits plus optional trailing single descriptor; non-flow-controlled transfers are split only by `ADM_MAX_XFER`; command list entry points to the descriptor array via bus address shifted right by 3.

## `sources/bpf-next/drivers/dma/sa11x0-dma.c`
- Purpose: SA11x0 DMAEngine slave/cyclic driver that multiplexes many virtual channels onto six physical DMA channels with double-buffer hardware.
- Important symbols/configuration: SA11x0 register/bit definitions (`DCSR_*`, `DDAR_*`), physical/virtual channel structs, SG-based descriptor `sa11x0_dma_desc`, static channel descriptions mapping string names to DDAR encodings.
- Dependencies: `virt-dma`, platform IRQ/MMIO resources, system sleep PM hooks.
- Integration role: virtual channels are created per peripheral endpoint; pending vchans are assigned to free physical channels by a tasklet; IRQs advance buffer A/B completions, optionally chain compatible descriptors, and deliver cyclic period callbacks. Driver exposes both slave SG and cyclic prep paths plus a filter map for named client requests.
- Risks: scheduling and ownership are heavily split between per-channel lock and device lock; suspend/resume snapshots raw DMA buffer registers and assumes in-flight descriptors remain coherent across sleep; residue calculation is best-effort based on current DMA address scanning SG segments.
- Study notes: hardware only supports native transfer direction per endpoint, enforced from `DDAR_RW`; large SG entries are internally split to respect `DMA_MAX_SIZE` while preserving alignment.

## `sources/bpf-next/drivers/dma/sf-pdma/Kconfig`
- Purpose: build-time option for SiFive PDMA support.
- Important symbols/configuration: `CONFIG_SF_PDMA` is tristate, depends on `HAS_IOMEM`, and selects `DMA_ENGINE` plus `DMA_VIRTUAL_CHANNELS`.
- Dependencies: controls compilation of `sf-pdma.o`.
- Integration role: enables the whole SiFive/Microchip PDMA DMAEngine driver.
- Risks: no platform-specific dependency beyond MMIO, so COMPILE_TEST-style builds may include it broadly.
- Study notes: help text is minimal; capabilities are clearer in the C sources.

## `sources/bpf-next/drivers/dma/sf-pdma/Makefile`
- Purpose: build rule for the SiFive PDMA driver.
- Important symbols/configuration: `obj-$(CONFIG_SF_PDMA) += sf-pdma.o`.
- Dependencies: tied directly to `CONFIG_SF_PDMA`.
- Integration role: single-object driver build, with all logic compiled from `sf-pdma.c`.
- Risks: none visible.
- Study notes: header-only companion `sf-pdma.h` is not listed here because it is included from the C translation unit.

## `sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.c`
- Purpose: SiFive/Microchip platform DMAEngine driver implementing memory-to-memory copy using per-channel MMIO registers and virt-dma descriptors.
- Important symbols/configuration: quirk `PDMA_QUIRK_NO_STRICT_ORDERING`; fallback `readq`/`writeq`; channel/tasklet machinery around `sf_pdma_desc`, `sf_pdma_chan`, and `sf_pdma`; descriptor reuse enabled on the DMAEngine device.
- Dependencies: `sf-pdma.h`, DMAEngine/virt-dma, DT `dma-channels`, platform IRQs, optional compatible-specific quirks from match data.
- Integration role: `sf_pdma_probe()` sizes channel array from DT, maps registers, installs per-channel done/error IRQ pairs, initializes DMAEngine memcpy capability, and registers an OF DMA controller using channel IDs. Submit path is `prep_dma_memcpy -> issue_pending -> program registers -> IRQ/tasklet completion`.
- Risks: only memcpy is advertised even though slave config storage exists; `sf_pdma_errbh_tasklet()` invokes the descriptor callback directly on final failure but does not visibly remove/complete/free the descriptor there; partial completion handling rewrites current descriptor addresses/size from hardware residue and resubmits.
- Study notes: done IRQ distinguishes full completion (`residue == 0`) from partial progress and reissues remaining bytes; Microchip MPFS disables strict ordering via compatible data.

## `sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.h`
- Purpose: register definitions, constants, and internal structs for the SiFive PDMA driver.
- Important symbols/configuration: register offsets and control bits, retry policy `MAX_RETRY`, `SF_PDMA_REG_BASE(ch)` macro, `struct pdma_regs`, `struct sf_pdma_desc`, `struct sf_pdma_chan`, `struct sf_pdma`, and quirk carrier `struct sf_pdma_driver_platdata`.
- Dependencies: DMAEngine core, virt-dma, driver implementation in `sf-pdma.c`.
- Integration role: centralizes the hardware programming model and runtime channel/device layout used by probe, submission, IRQ, and cleanup code.
- Risks: several channel fields (`cfg`, `attr`, `dma_dev_addr`, `dma_dev_size`, PM state) are provisioned but unused in the visible implementation, suggesting incomplete slave-mode support or reserved expansion.
- Study notes: address/size registers are 64-bit, hence the local `readq`/`writeq` shims in the C file.

## `sources/bpf-next/drivers/dma/sh/Kconfig`
- Purpose: configuration menu for Renesas/SuperH DMA support and related controllers.
- Important symbols/configuration: base helper option `SH_DMAE_BASE`; controller options `SH_DMAE`, `RCAR_DMAC`, `RENESAS_USB_DMAC`, `RZ_DMAC`; `RENESAS_DMA` internal bool selected by others.
- Dependencies: architecture guards (`SUPERH`, `ARCH_RENESAS`, `COMPILE_TEST`) and DMA engine core.
- Integration role: controls which SH/Renesas DMA helper/core drivers build within `drivers/dma/sh/`.
- Risks: none visible in the config text.
- Study notes: `SH_DMAE_BASE` is the shared helper layer; individual controllers opt into it or directly select `RENESAS_DMA`.

## `sources/bpf-next/drivers/dma/sh/Makefile`
- Purpose: build rules for SuperH/Renesas DMA helper and controller drivers.
- Important symbols/configuration: `shdma-base.o` behind `CONFIG_SH_DMAE_BASE`; composite `shdma.o` from `shdmac.o`; standalone objects for `rcar-dmac`, `usb-dmac`, and `rz-dmac`.
- Dependencies: Kconfig symbols from `drivers/dma/sh/Kconfig`.
- Integration role: organizes shared helper vs controller-specific object generation.
- Risks: none visible.
- Study notes: `shdma-y`/`shdma-objs` pattern indicates `shdma.o` is a multi-object aggregate even though only `shdmac.o` is currently listed here.
