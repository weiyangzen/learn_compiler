## `sources/bpf-next/drivers/mmc/host/mxcmmc.c`
- Purpose: Freescale i.MX21/i.MX31/MPC512x SDHC host driver implementing MMC core `mmc_host_ops` for request submission, bus/power setup, RO/CD handling, and optional SDIO IRQ support.
- Important symbols/configuration: `struct mxcmci_host` holds request state, DMA channel/descriptor, clocks, watchdog, SoC type, and platform-data hooks. Register/bitfield macros describe controller ABI. `mxcmci_of_match` selects `IMX21_MMC`/`IMX31_MMC`/`MPC512X_MMC`. PPC builds use big-endian MMIO helpers and buffer byte swapping.
- Data/command path: `mxcmci_request()` sets up DMA or PIO, `mxcmci_start_cmd()` programs response mode and IRQ mask, `mxcmci_cmd_done()` transitions into data transfer or request completion, and `mxcmci_data_done()`/`mxcmci_datawork()` finish transfer and optionally send STOP. PIO uses `mxcmci_pull()`/`push()` plus busy polling; DMA uses `dmaengine_prep_slave_sg()` with a watchdog timeout.
- Dependencies/integration: MMC core, regulator helpers, DT parsing via `mmc_of_parse()`, optional platform callbacks from `imxmmc_platform_data`, generic DMAEngine or legacy i.MX DMA selection, two clocks (`ipg`, `per`), and card-detect via DAT3 IRQ or platform callback.
- Risks: mutable shared state (`req`, `cmd`, `data`) is touched from IRQ, workqueue, DMA callback, and watchdog paths; DMA falls back silently to PIO on alignment/size limits; watchdog forcibly nulls request state; `dma_map_sg()` is treated as requiring `nents == sg_len`; suspend/resume only toggles clocks and does not visibly restore controller registers.
- Study notes: focus on the DMA-vs-PIO split, the `use_sdio`/IRQ mask handling, the IMX31 SDIO 4-bit quirk in `mxcmci_init_card()`, and the big-endian MPC512x compatibility path.

## `sources/bpf-next/drivers/mmc/host/mxs-mmc.c`
- Purpose: Freescale MXS SSP-based MMC/SD/SDIO host driver built around DMA-driven command/data transactions.
- Important symbols/configuration: `struct mxs_mmc_host` wraps `struct mxs_ssp` plus current request state, bus width, SDIO IRQ enable, and a `broken_cd` flag. `mxs_mmc_dt_ids` maps DT compatibles to SSP generations.
- Data/command path: `mxs_mmc_start_cmd()` dispatches by MMC command type to `mxs_mmc_bc()`, `mxs_mmc_ac()`, or `mxs_mmc_adtc()`. All command submission is expressed as SSP PIO words sent through DMA; ADTC first stages command words, then re-prepares DMA for data SGs. Completion is mostly driven by DMA callback `mxs_mmc_dma_irq_callback()` and `mxs_mmc_request_done()`.
- Dependencies/integration: MMC core, GPIO CD/RO helpers, regulator `vmmc`, `stmp_reset_block()`, `mxs_ssp_set_clk_rate()`, DMAEngine, and platform resources/DT.
- Risks: IRQ handler records protocol errors but does not itself finish requests; completion depends on DMA callback ordering. `dma_map_sg()` return value is ignored in `mxs_mmc_prep_dma()`. Read data size may be coerced to one block if SG byte count mismatches `blocks * blksz`, which avoids bad programming but hides malformed requests.
- Study notes: the core design is “DMA for everything”, including command-only traffic; inspect the old/new SSP register layout branches and how timeout programming is derived from `timeout_ns` via `mxs_ns_to_ssp_ticks()`.

## `sources/bpf-next/drivers/mmc/host/of_mmc_spi.c`
- Purpose: OpenFirmware/firmware-node glue that synthesizes `mmc_spi_platform_data` for the generic MMC-over-SPI driver.
- Important symbols/configuration: `struct of_mmc_spi` embeds `mmc_spi_platform_data` plus card-detect IRQ. `mmc_spi_get_pdata()` lazily allocates/populates platform data from firmware properties; `mmc_spi_put_pdata()` frees it.
- Dependencies/integration: SPI core, MMC core voltage parsing via `mmc_of_parse_voltage()`, firmware property API, threaded IRQ registration for detect IRQ, and existing `dev->platform_data` conventions.
- Integration role: this file is not a host driver; it adapts OF-described SPI devices into the older platform-data contract expected by `mmc_spi`.
- Risks: relies on `dev->platform_data` ownership discipline; only sets a small subset of capabilities (`ocr_mask`, poll vs IRQ detect, high-speed caps); if allocation or voltage parsing fails, caller just receives `NULL`.
- Study notes: useful as a minimal example of firmware-to-platform-data shimming and of how MMC SPI card-detect can be represented either as IRQ-backed `init/exit` hooks or polling via `MMC_CAP_NEEDS_POLL`.

## `sources/bpf-next/drivers/mmc/host/omap.c`
- Purpose: legacy OMAP MMC host driver supporting multi-slot controllers, DMA/PIO transfer, cover-switch logic, and older OMAP1/OMAP2 register layouts.
- Important symbols/configuration: `struct mmc_omap_host` is the shared controller object; `struct mmc_omap_slot` models per-slot power, cover, queued request, and GPIO/platform hooks. Many register macros depend on `reg_shift`; feature bits distinguish OMAP generations.
- Data/command path: `mmc_omap_request()` arbitrates controller ownership per slot, `mmc_omap_prepare_data()` chooses DMA or SG-miter PIO, `mmc_omap_start_command()` programs response/data mode, and IRQ path `mmc_omap_irq()` handles FIFO service, protocol errors, end-of-command, and end-of-data. STOP/abort sequences are delegated to work items.
- Dependencies/integration: MMC core, DMAEngine, per-slot platform data (`omap_mmc_platform_data`), optional GPIOs for power/cover/switch, clocks `ick`/`fck`, custom workqueue, and sysfs attributes for slot metadata.
- Risks: concurrency is complex across slot arbitration, IRQ, DMA callback, timers, and workqueue. Abort handling disables IRQ and performs recovery asynchronously. DMA and end-of-data completion are synchronized via `brs_received`/`dma_done` flags. The driver expects platform data and refuses pure DT usage beyond a minimal OF match.
- Study notes: the distinctive part is multi-slot sharing of one controller. Track `mmc_omap_select_slot()`/`mmc_omap_release_slot()` first, then study DMA-vs-PIO flow and cover-switch polling behavior.

## `sources/bpf-next/drivers/mmc/host/omap_hsmmc.c`
- Purpose: OMAP2430+ high-speed MMC/SD/SDIO host driver with DMA, runtime PM, optional dual-voltage switching, SDIO wake IRQ support, and HS/DDR modes.
- Important symbols/configuration: `struct omap_hsmmc_host` stores request state, cached register context, DMA channels, regulators (`vmmc`, `vqmmc`, `pbias`), PM/wake bookkeeping, and platform-data/controller flags. DT matching injects `reg_offset` and controller quirks into `omap_hsmmc_platform_data`.
- Data/command path: `omap_hsmmc_request()` prepares DMA, optionally sends SBC, starts DMA, and programs CMD. IRQ handling is split between `omap_hsmmc_irq()` and `omap_hsmmc_do_irq()`, with explicit handling for AC12 errors, response-busy commands, and DMA completion races via `dma_ch`/`req_in_progress`.
- Dependencies/integration: MMC core pre/post request hooks, runtime PM, regulators, DMAEngine, pinctrl for wakeup muxing, DT properties such as `ti,dual-volt`/`ti,non-removable`, and debugfs register dump support.
- Risks: power, PM, and IRQ state interact tightly; SDIO wake handling depends on a second IRQ and pinctrl state correctness; DMA path assumes block-size alignment and 4-byte multiple transfers; context-restore logic compares raw register snapshots to detect loss. Error paths can terminate DMA and complete the request from either IRQ or DMA callback side.
- Study notes: key areas are the regulator/pbias sequencing, `AUTO_CMD23` support, runtime suspend/resume with pending SDIO IRQ detection, and the multiblock-read quirk installation for specific OMAP3 revisions.

## `sources/bpf-next/drivers/mmc/host/owl-mmc.c`
- Purpose: Actions Semi Owl SD/MMC host driver using an external DMAEngine channel and a mostly synchronous request model.
- Important symbols/configuration: `struct owl_mmc_host` tracks controller base, reset, clock, completions for command/DMA, current request state, and DDR50 mode. Register macros expose Owl-specific command/response/data state machine bits.
- Data/command path: `owl_mmc_request()` optionally prepares DMA, submits DMA, sends the command, then waits synchronously for command completion and DMA completion. `owl_mmc_send_cmd()` derives controller transfer mode from MMC response type and whether data is attached. IRQ handler only signals transfer-end completion.
- Dependencies/integration: MMC core, GPIO CD/RO helpers, DT parsing, reset controller, one external DMA channel named `"mmc"`, and clock programming through `clk_round_rate()`/`clk_set_rate()`.
- Risks: request path blocks waiting for completions instead of using a fully asynchronous state machine; `dma_map_sg()` and `dmaengine_slave_config()` return values are not validated robustly; only 4-bit SD capability is advertised and file explicitly notes missing SDIO support; DDR50 disable path clears the software flag but does not visibly clear the hardware DDR bit.
- Study notes: simpler than most host drivers here; useful to study for the controller’s mode encoding, delay-chain selection by target clock, and how a host driver can expose voltage switching via a single pad-control bit.

## `sources/bpf-next/drivers/mmc/host/pxamci.c`
- Purpose: PXA2xx/PXA27x/PXA3xx MMC interface driver handling quirky hardware with mandatory clock stop/start, limited transfer observability, and DMA-based data movement.
- Important symbols/configuration: `struct pxamci_host` stores clock/power state, request pointers, interrupt mask, DMA channels for RX/TX, and platform-data hooks. `mmc_has_26MHz()` enables high-speed caps on newer PXA parts. OF support only parses generic MMC properties plus a PXA-specific detect-delay property.
- Data/command path: `pxamci_request()` stops the clock, configures data/DMA if present, then starts the command. `pxamci_cmd_done()` parses the odd response FIFO format and gates transition into data phase. `pxamci_data_done()` unmaps DMA, converts status bits to MMC errors, and sends STOP if needed. Write DMA on PXA27x is delayed until command completion due to erratum #91.
- Dependencies/integration: MMC core, regulator or GPIO/platform-data power control, GPIO CD/RO helpers, DMAEngine, CPU-type conditionals (`cpu_is_pxa*()`), and optional platform init/exit callbacks.
- Risks: SG count is forced to `NR_SG = 1` because the driver cannot know partial write progress; several silicon errata are encoded in-line; IRQ bits cannot be explicitly cleared, so masking discipline matters; DMA setup does not show strong failure unwinding after `dma_map_sg()`/prep failures.
- Study notes: the most important material is the hardware-quirk handling: response unpacking, clock-stop requirement, errata #42 and #91, and the choice to expose only one SG segment despite DMA support.

## `sources/bpf-next/drivers/mmc/host/pxamci.h`
- Purpose: register map and bit definitions for the PXA MMC controller used by `pxamci.c`.
- Important symbols/configuration: register offsets (`MMC_STRPCL`, `MMC_STAT`, `MMC_CMDAT`, FIFO/data regs), status/error bits, command format bits (`CMDAT_*`), interrupt masks (`MMC_I_MASK_ALL`, `END_CMD_RES`, `DATA_TRAN_DONE`, `SDIO_INT`), and FIFO control constants.
- Dependencies/integration: consumed directly by `pxamci.c`; CPU-config-dependent `MMC_I_MASK_ALL` changes interrupt mask width for PXA27x/PXA3xx.
- Risks: header documents the controller ABI but not behavior; misuse of status vs interrupt definitions would be easy because some names overlap semantically.
- Study notes: read this alongside `pxamci_start_cmd()`, `pxamci_cmd_done()`, and `pxamci_irq()` to map software state transitions onto raw register bits.

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi.h`
- Purpose: shared internal header for Renesas SDHI host variants, defining platform description, quirks, DMA-private state, SCC tuning data, and exported probe/PM helpers.
- Important symbols/configuration: `struct renesas_sdhi_of_data` describes per-compatible flags/caps/bus width/SCC offsets/segment limits; `struct renesas_sdhi_quirks` captures HS400, DMA, and tuning quirks; `struct renesas_sdhi` is the private runtime object layered on top of `tmio_mmc`.
- Dependencies/integration: tightly coupled to `tmio_mmc_host`/`tmio_mmc_data`, DMAEngine, reset control, pinctrl, regulator framework, and the two concrete DMA backends.
- Risks: many behaviors are selected by quirk flags and `of_data`; understanding a specific SoC requires resolving both. The header also establishes shared state (`needs_adjust_hs400`, tap bitmaps, `card_is_sdio`) that later code mutates across tuning and IRQ paths.
- Study notes: start here before reading the Renesas source files; it explains the abstraction boundary between common SDHI logic and backend-specific DMA drivers.

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_core.c`
- Purpose: common Renesas SDHI core atop the `tmio_mmc` framework, covering clocks, voltage switching, tuning/SCC logic, HS400 handling, reset/context operations, optional internal VQMMC regulator exposure, and common probe/remove/PM helpers.
- Important symbols/configuration: version constants distinguish Gen2/Gen3 hardware; many helpers pivot on `tmio_mmc` hooks (`set_clock`, `write16_hook`, `execute_tuning`, `check_retune`, `fixup_request`). SCC register definitions drive SDR104/HS200/HS400 tuning and retune correction. `renesas_sdhi_probe()` merges platform data, OF data, and quirks into a configured `tmio_mmc_host`.
- Dependencies/integration: tmio MMC core is central. Also uses clocks (`clk`, optional `clkh` and `cd`), pinctrl for 1.8V states, reset controller, regulator framework, PM domains/runtime PM, and MMC retuning APIs.
- Risks: behavior varies heavily by SoC version and quirks. Tuning code duplicates taps across two passes and chooses the center of the longest valid run; mistakes in tap tables or quirk selection directly affect high-speed reliability. The internal `vqmmc-regulator` child-node path means controller registers can act as a software regulator provider. Reset/preserve semantics depend on external runtime PM/reset ordering.
- Study notes: break the file into themes: clock selection, SCC/tuning, HS400 adjustments, request-time SCC error checking, then probe wiring into `tmio_mmc`. The tuning logic is the most distinctive and hardware-specific part.

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_internal_dmac.c`
- Purpose: Renesas SDHI backend using the controller’s internal DMAC instead of external SYS DMAC channels.
- Important symbols/configuration: internal DMAC register set (`DM_CM_*`), DMA cookie enum for pre-mapped vs mapped SG state, a large set of per-SoC `of_data` and `quirks`, plus `sdhi_quirks_match` for SOC-revision overrides. `global_flags` serializes broken shared RX-DMAC usage on some SoCs.
- Data/DMA path: backend implements `tmio_mmc_dma_ops`: map SG, program DMAC mode/address, start transfer from deferred work, pair DMAC-end and SD-access-end events with `end_flags`, and complete via workqueue. Pre/post request hooks support mapping reuse.
- Dependencies/integration: layered on `renesas_sdhi_probe()` with common core logic from `renesas_sdhi_core.c`, plus `tmio_mmc` DMA hook contract. Depends on SoC ID matching for late quirk overrides.
- Risks: DMA works only for single aligned SG entry on many configurations (`max_segs = 1`, 128-byte alignment requirement). RX path may be forcibly serialized globally. Multiple fallback paths disable DMA and revert to PIO. Quirk explosion means board behavior is highly data-driven.
- Study notes: understand this file as policy plus DMA glue: first resolve which `of_data`/quirks apply, then follow `renesas_sdhi_internal_dmac_start_dma()` and the paired `DMA`/`DATAEND` completion bits.

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_sys_dmac.c`
- Purpose: Renesas SDHI backend using external system DMAEngine channels rather than the controller’s internal DMAC.
- Important symbols/configuration: small set of `of_data` profiles for default/RZ/R-Car Gen1/Gen2 hardware, runtime PM ops, and a `tmio_mmc_dma_ops` implementation built on generic DMAEngine channels.
- Data/DMA path: `renesas_sdhi_sys_dmac_request_dma()` acquires/configures RX/TX channels and a bounce page; `start_dma_rx()`/`start_dma_tx()` validate alignment, optionally substitute the bounce buffer, map SG, and submit a single DMA descriptor. Callback waits for the MMC `DATAEND` completion before calling `tmio_mmc_do_data_irq()`.
- Dependencies/integration: sits on top of `renesas_sdhi_probe()` and `tmio_mmc`; needs compatible DMA channels, SG mapping, and a completion object coordinated with the core’s data-end hook.
- Risks: DMA failure permanently drops back to PIO by releasing both channels. Minimum DMA length is 8 bytes. Alignment rules are strict and can trigger bounce-buffer or PIO fallback. Unlike the internal-DMAC backend, no pre/post request mapping reuse is implemented.
- Study notes: compare with `renesas_sdhi_internal_dmac.c` to see the split between shared SDHI logic and backend-specific DMA mechanics; this backend is simpler, more generic, and more dependent on DMAEngine channel availability.
