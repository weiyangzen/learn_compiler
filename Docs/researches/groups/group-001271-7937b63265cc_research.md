## `sources/bpf-next/drivers/dma/ste_dma40.c`
- Purpose: full DMAengine driver for the ST-Ericsson DMA40 controller, covering logical and physical channels, memcpy/slave/cyclic transfers, interrupt handling, DT probing, and runtime/system PM.
- Important symbols: `stedma40_platform_data`, `d40_desc`, `d40_chan`, `d40_phy_res`, `d40_base`, `d40_gen_dmac`; revision-specific tables `il_v4a`/`il_v4b`, `dma_init_reg_v4a`/`dma_init_reg_v4b`; LCLA/LCPA constants and memcpy defaults.
- Core flow: `stedma40_filter()` selects/configures a channel, `d40_alloc_chan_resources()` binds a physical resource, `d40_prep_sg()` builds LLIs, `d40_tx_submit()` queues work, `d40_issue_pending()` starts it, `d40_handle_interrupt()` + `dma_tc_handle()` + `dma_tasklet()` complete it, and `d40_free_dma()` tears it down.
- Dependencies: Linux DMAengine core, scatterlists, platform/OF APIs, AMBA PrimeCell ID probing, clk/regulator/pm_runtime, plus low-level helpers from `ste_dma40.h` and `ste_dma40_ll.h`.
- Integration role: exposes three DMA devices (`dma_slave`, `dma_memcpy`, `dma_both`), translates OF DMA specifiers in `d40_xlate()`, and adapts behavior to controller revision and platform data.
- Risks: concurrency is dense across channel locks, shared physical-resource locks, interrupt/tasklet context, and PM; LCLA allocation/sync depends on strict alignment and DMA cache maintenance; logical-channel start/stop includes hardware workarounds and partial reload logic; probe error handling is intricate, and `d40_probe()` collapses `d40_of_probe()` failure to `-ENOMEM`.
- Study notes: track the difference between logical LCPA/LCLA programming and physical register programming; `soft_lli` is a hardware-bug workaround that changes transfer progression semantics; the resource model is “many logical channels may share one physical channel”.

## `sources/bpf-next/drivers/dma/ste_dma40.h`
- Purpose: public configuration header for DMA40 clients and the driver’s low-level builder code.
- Important symbols: `STEDMA40_MAX_SEG_SIZE`, `STEDMA40_MAX_PHYS`, mode enums (`stedma40_mode`, `stedma40_mode_opt`), burst/element-size constants, `stedma40_half_channel_info`, and `stedma40_chan_cfg`.
- Dependencies: DMAengine enums such as `enum dma_transfer_direction` and `enum dma_slave_buswidth`.
- Integration role: acts as the configuration ABI between board/client code, the top-level driver, and the LLI generation helpers.
- Risks: several constants are alias-style encodings rather than literal sizes (`STEDMA40_PSIZE_LOG_*` reuse physical values); `dev_type == -1` is used for memcpy memory endpoints; callers must satisfy hardware constraints later enforced in `d40_validate_conf()`.
- Study notes: map `mode_opt` to `d40_get_prmo()`, and map `src_info`/`dst_info` fields to `d40_phy_cfg()` / `d40_log_cfg()` in the low-level file.

## `sources/bpf-next/drivers/dma/ste_dma40_ll.c`
- Purpose: converts DMA40 channel configuration plus scatterlists into hardware-ready physical or logical linked-list items.
- Important symbols: `d40_log_cfg()`, `d40_phy_cfg()`, `d40_phy_fill_lli()`, `d40_phy_sg_to_lli()`, `d40_log_sg_to_lli()`, `d40_log_lli_lcpa_write()`, `d40_log_lli_lcla_write()`.
- Dependencies: register/bitfield definitions from `ste_dma40_ll.h`, public channel config from `ste_dma40.h`, and DMAengine/scatterlist types.
- Integration role: used by `ste_dma40.c` during descriptor preparation and descriptor loading; this file is the format encoder, not the scheduler.
- Risks: transfer segmentation and width/burst math must stay consistent with the top-level length calculation; physical LLIs require alignment and valid element counts; `d40_width_to_bits()` silently treats unsupported widths as 32-bit; logical fill path uses `BUG_ON()` for oversized ECNT.
- Study notes: physical mode writes real DMA addresses and next-link pointers; logical mode builds LCSP memory images split across LCPA and optional LCLA, with the caller responsible for later linking and DMA sync.

## `sources/bpf-next/drivers/dma/ste_dma40_ll.h`
- Purpose: shared hardware register map, bitfield definitions, LLI structure layouts, and helper prototypes for the DMA40 driver.
- Important symbols: register offsets (`D40_DREG_*`, `D40_CHAN_REG_*`), event/group mapping macros, LCSP bitfields, `struct d40_phy_lli`, `struct d40_log_lli`, `struct d40_log_lli_full`, `enum d40_lli_flags`.
- Dependencies: this header is hardware-ABI-sensitive and is consumed directly by both `ste_dma40.c` and `ste_dma40_ll.c`.
- Integration role: defines the binary layout DMA hardware fetches from memory; struct size/alignment comments are operational requirements, not documentation only.
- Risks: editing offsets/bitfields or struct layout incorrectly will corrupt hardware programming; there is a visible comment/prototype naming mismatch around `d40_log_cfg()` output (`lcsp2` in prototype comment vs LCSP3 usage in code).
- Study notes: distinguish physical register semantics from logical-memory semantics even when field names are reused; LCPA/LCLA structures are central to understanding logical transfer reload behavior.

## `sources/bpf-next/drivers/dma/stm32/Kconfig`
- Purpose: build-time configuration menu for STM32 DMA-family drivers.
- Important symbols: `STM32_DMA`, `STM32_DMAMUX`, `STM32_MDMA`, `STM32_DMA3`, with their dependency/select relationships.
- Dependencies: ties these drivers to `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `OF`, and STM32/COMPILE_TEST platform selection.
- Integration role: gates which STM32 DMA implementations and the DMAMUX router can be built into the kernel.
- Risks: `STM32_DMAMUX` depends specifically on `STM32_DMA`, so this file does not describe a DMAMUX-for-DMA3 path; `STM32_DMA3` is `tristate` while older STM32 DMA options are `bool`.
- Study notes: use this file to understand feature partitioning before reading code: legacy DMA, mux, MDMA, and DMA3 are separate drivers.

## `sources/bpf-next/drivers/dma/stm32/Makefile`
- Purpose: object-file wiring for STM32 DMA drivers.
- Important symbols: `obj-$(CONFIG_STM32_DMA)`, `obj-$(CONFIG_STM32_DMAMUX)`, `obj-$(CONFIG_STM32_MDMA)`, `obj-$(CONFIG_STM32_DMA3)`.
- Dependencies: directly mirrors the Kconfig symbols.
- Integration role: determines which translation units enter the build for each selected controller/router.
- Risks: minimal in isolation; behavior is entirely configuration-driven.
- Study notes: confirms the STM32 code here is split into independent driver objects rather than one aggregated module.

## `sources/bpf-next/drivers/dma/stm32/stm32-dma.c`
- Purpose: DMAengine driver for the older STM32 DMA controller with up to 8 streams, supporting slave SG, cyclic, and optional memcpy mode.
- Important symbols: `stm32_dma_cfg`, `stm32_dma_chan_reg`, `stm32_dma_desc`, `stm32_dma_chan`, `stm32_dma_device`; register helpers; transfer tuners such as `stm32_dma_set_xfer_param()`, burst/FIFO helpers, and pause/resume support.
- Core flow: OF translation via `stm32_dma_of_xlate()` picks a stream config, `stm32_dma_slave_config()` stores runtime config, prep functions build `stm32_dma_desc` SG snapshots, `stm32_dma_start_transfer()` programs hardware, and `stm32_dma_chan_irq()` advances/completes transfers.
- Dependencies: `virt-dma`, per-stream IRQs, runtime PM, clocks/resets, OF DMA controller registration, and an optional `st,mem2mem` DT property.
- Integration role: registers a DMAengine controller/provider for STM32 SoCs, and optionally exposes memcpy in addition to slave/cyclic paths.
- Risks: cyclic and double-buffer pause/resume logic is subtle and temporarily disables `CIRC`/`DBM`; residue computation explicitly acknowledges races with hardware CT switching; FIFO/burst heuristics depend on alignment and threshold choices; MDMA trigger support overloads `dma_slave_config.peripheral_size` / `peripheral_config`.
- Study notes: `chan_reg` is a software shadow/template for hardware registers per SG element; descriptor execution is single-active-desc plus queued `virt-dma`; compare non-cyclic SG progression with cyclic double-buffer progression.

## `sources/bpf-next/drivers/dma/stm32/stm32-dma3.c`
- Purpose: DMAengine driver for STM32 DMA3, using hardware linked-list descriptors, richer security/CID controls, and support for slave, cyclic, and memcpy transfers.
- Important symbols: `stm32_dma3_hwdesc`, `stm32_dma3_lli`, `stm32_dma3_swdesc`, `stm32_dma3_chan`, `stm32_dma3_ddata`, `stm32_dma3_dt_conf`; prep helpers `stm32_dma3_chan_prep_hw()` and `stm32_dma3_chan_prep_hwdesc()`, residue helper `stm32_dma3_chan_set_residue()`, and RIF/CID screening via `stm32_dma3_check_rif()`.
- Dependencies: `virt-dma`, DMA pools for descriptor allocation, runtime PM, clk/reset, OF DMA provider registration, and hardware security/semaphore registers.
- Integration role: registers a per-channel DMAengine controller, filters channels dynamically via `dma_request_channel()`, and uses OF arguments to pre-seed channel behavior (`req_line`, FIFO expectation, transfer flags).
- Risks: descriptor layout is tightly ABI-coupled (`__packed __aligned(32)` plus `CLLR` addressing rules); channel availability depends on secure/CID/semaphore state; low-power resume must restore semaphores; the driver may refactor one SG element into multiple hardware LLIs, affecting interrupt cadence and residue interpretation.
- Study notes: separate DT-provided channel policy (`dt_config`) from runtime `dma_slave_config`; `config_set` controls how much memcpy/slave setup is inferred; `TCEM` and linked-list refactoring are key to understanding completion behavior.

## `sources/bpf-next/drivers/dma/stm32/stm32-dmamux.c`
- Purpose: DMA router driver for STM32 DMAMUX, mapping abstract request lines onto downstream DMA master channels.
- Important symbols: `stm32_dmamux`, `stm32_dmamux_data`, `stm32_dmamux_route_allocate()`, `stm32_dmamux_free()`, the `dma_inuse` bitmap, and CCR backup array for suspend/resume.
- Dependencies: OF DMA router support, runtime PM, clk/reset, and downstream DMA masters referenced through the `"dma-masters"` property.
- Integration role: allocates a free DMAMUX output, rewrites the caller’s DMA specifier into the downstream master’s expected 4-cell form, programs `STM32_DMAMUX_CCR(chan)`, and releases mappings through `route_free`.
- Risks: channel space is capped at 32 outputs; supported master compatibility matching is hardcoded to `"st,stm32-dma"`; route allocation mutates `dma_spec` in place and relies on correct phandle/node lifetime handling; suspend/resume restores raw CCR state only.
- Study notes: the router’s main job is spec translation plus channel accounting; `dma_reqs[]` stores per-master capacity so a flat DMAMUX channel index can be mapped back to the correct master and local channel number.
