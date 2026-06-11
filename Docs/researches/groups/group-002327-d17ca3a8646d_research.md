## `sources/bpf-next/drivers/mmc/host/sunplus-mmc.c`
- Purpose: platform MMC/SD/SDIO host driver for `sunplus,sp7021-mmc`; wraps register-level command/data sequencing, DMA/PIO selection, bus timing, and runtime PM around Linux `mmc_host_ops`.
- Important symbols/config: `struct spmmc_host`, `struct spmmc_tuning_info`, large register/bitfield map, `SPMMC_MAX_DMA_MEMORY_SECTORS=8`, `SPMMC_MAX_BLK_COUNT=65536`, `spmmc_request()`, `spmmc_check_error()`, `spmmc_execute_tuning()`, threaded IRQ pair `spmmc_irq()`/`spmmc_func_finish_req()`.
- Dependencies/integration: uses MMC core (`mmc_of_parse`, `mmc_send_tuning`, `mmc_request_done`), DMA mapping APIs, clocks/resets/runtime PM, and DT matching via `spmmc_of_table`; probe sets host limits and adds the host directly.
- Risks/study notes: `spmmc_prepare_data()` can set `data->error` on DMA-map failure but `spmmc_request()` still triggers the command and later `spmmc_check_error()` may overwrite success state; tuning loop breaks on first passing sample so `candidate_dly` never accumulates a full window despite `spmmc_find_best_delay()` expecting one; reset path documents a hardware DMA-reset ordering bug that is central to controller reliability.

## `sources/bpf-next/drivers/mmc/host/sunxi-mmc.c`
- Purpose: Allwinner `sunxi` SD/MMC host controller driver supporting multiple SoC variants via per-compatible `sunxi_mmc_cfg` tables, DMA descriptors, clock/timing modes, voltage switching, and runtime PM.
- Important symbols/config: `struct sunxi_mmc_host`, `struct sunxi_mmc_cfg`, `struct sunxi_idma_des`; request flow is `sunxi_mmc_request()` -> DMA setup/start -> IRQ accumulation -> `sunxi_mmc_finalize_request()`; timing/clock policy lives in `sunxi_mmc_clk_set_rate()`/`sunxi_mmc_clk_set_phase()`.
- Dependencies/integration: depends on `sunxi-ng` clock helpers (`sunxi_ccu_set/get_mmc_timing_mode`), regulators, reset controller, DT match data, MMC core voltage-switch and SDIO-IRQ callbacks; coherent descriptor memory is allocated in probe.
- Risks/study notes: `sunxi_mmc_map_dma()` calls `dma_map_sg()` before validating SG alignment and returns `-EINVAL` without unmapping on alignment failure; all interrupt error cases collapse mostly to `-ETIMEDOUT` in finalize, so software-visible error fidelity is coarse; new/old timing mode handling is highly SoC-specific and gates higher-speed capabilities.

## `sources/bpf-next/drivers/mmc/host/tifm_sd.c`
- Purpose: TI FlashMedia SD host driver layered on `tifm` socket events; supports DMA or PIO transfers, stop-command orchestration, and deferred completion via workqueue plus watchdog timer.
- Important symbols/config: module params `no_dma` and `fixed_timeout`; `struct tifm_sd` tracks request state, SG progress, bounce buffer, carry byte, and timer; key flow is `tifm_sd_request()` -> IRQ-driven `tifm_sd_card_event()` / `tifm_sd_data_event()` -> `tifm_sd_check_status()` -> `tifm_sd_end_cmd()`.
- Dependencies/integration: integrates with `struct tifm_dev` callbacks (`sock->card_event`, `sock->data_event`), `tifm_map_sg()`/`tifm_unmap_sg()`, MMC host ops, and system bottom-half workqueue `system_bh_wq`.
- Risks/study notes: fixed 1s request timeout is hardcoded and explicitly not driven by `cmd->busy_timeout`; `tifm_sd_op_flags()` only handles `MMC_RSP_NONE/R1/R1B/R2/R3` and `BUG()`s otherwise; odd-byte FIFO packing and `DATA_CARRY` handling are subtle and central to correctness when DMA cannot cover aligned full blocks.

## `sources/bpf-next/drivers/mmc/host/tmio_mmc.h`
- Purpose: shared TMIO/MMC register definitions, bit masks, host data structures, DMA-ops contract, exported core APIs, and access helpers for TMIO-family controller implementations.
- Important symbols/config: `struct tmio_mmc_host`, `struct tmio_mmc_dma_ops`, register offsets like `CTL_SD_CMD`, merged status/mask semantics (`CTL_STATUS`, `CTL_IRQ_MASK`), and flags such as `TMIO_MASK_IRQ`, `CARD_OPT_*`, `DMA_ENABLE_DMASDRW`.
- Dependencies/integration: consumed by `tmio_mmc_core.c` and wrapper drivers such as `uniphier-sd.c`; host embeds callback hooks (`set_clock`, `clk_enable`, `reset`, `check_retune`, DMA ops) so platform drivers supply SoC-specific behavior without duplicating the core.
- Risks/study notes: helper layer assumes register layout may be 16/32/64-bit via `bus_shift` and port-width flags; `sd_ctrl_write32_as_16_and_16()` special-cases IRQ/status writes with `sdcard_irq_setbit_mask`, so wrappers must understand those side effects; this header is ABI-like for all TMIO-derived drivers in-tree.

## `sources/bpf-next/drivers/mmc/host/tmio_mmc_core.c`
- Purpose: generic TMIO MMC core implementing request lifecycle, PIO data movement, DMA handoff hooks, IRQ handling, card detect/SDIO IRQ, power/clock transitions, timeout recovery, and host probe/remove/runtime PM.
- Important symbols/config: exported entry points `tmio_mmc_host_alloc/probe/remove`, `tmio_mmc_irq`, runtime PM helpers, request engine `tmio_process_mrq()`, command/data handlers `tmio_mmc_cmd_irq()` / `tmio_mmc_data_irq()`, and timeout fallback `tmio_mmc_reset_work()`.
- Dependencies/integration: consumes `tmio_mmc_host` callbacks from the header and platform `tmio_mmc_data`; visible integration point is `uniphier-sd.c`, which supplies clocks, DMA ops, and host-specific flags while reusing this core wholesale.
- Risks/study notes: concurrency is intricate, using `host->mrq = ERR_PTR(...)` sentinels to serialize `.set_ios()`, timeout reset work, and request submission; auto-CMD12 support is limited and nonstandard stop commands are only warned about; response reconstruction is controller-specific and intentionally rewrites short vs 136-bit response ordering.

## `sources/bpf-next/drivers/mmc/host/toshsd.c`
- Purpose: Toshiba PCI SD host controller driver using MMIO plus PCI config-space controls for clock, power, LED, and interrupts; request path is PIO with threaded data IRQ handling.
- Important symbols/config: `toshsd_init()`, `__toshsd_set_ios()`, `toshsd_request()`, `toshsd_irq()`/`toshsd_thread_irq()`, `toshsd_start_cmd()`/`toshsd_start_data()`; it exposes only 4-bit data and simple stop handling.
- Dependencies/integration: depends on `toshsd.h` register map, PCI resource/PM APIs, MMC core, and `sg_mapping_iter` for threaded PIO transfers; probe wires a single `request_threaded_irq`.
- Risks/study notes: no DMA path; `toshsd_thread_irq()` transfers `count >> 2` words and assumes block sizes effectively align to 4 bytes; `MMC_STOP_TRANSMISSION` is short-circuited in software with synthetic response content instead of normal hardware response flow; on non-timeout errors IRQ path reinitializes the controller aggressively.

## `sources/bpf-next/drivers/mmc/host/toshsd.h`
- Purpose: hardware register/bit definition header for the Toshiba PCI SD host controller plus `struct toshsd_host`.
- Important symbols/config: PCI config offsets (`SD_PCICFG_*`), MMIO register map (`SD_CMD`, `SD_CARDSTATUS`, `SD_DATAPORT`, etc.), command encoding bits, interrupt/status/error bits, `HCLK=33MHz`, and `IRQ_DONT_CARE_BITS`.
- Dependencies/integration: included by `toshsd.c`; the host struct stores current request/command/data, `sg_mapping_iter`, MMIO base, PCI device, and spinlock state used by the driver’s PIO/IRQ flow.
- Risks/study notes: this file encodes controller behavior assumptions that directly drive the software state machine, notably fixed PCI clock derivation, active-low write-protect/card-detect interpretation, and command/response format constants reused verbatim in request setup.

## `sources/bpf-next/drivers/mmc/host/uniphier-sd.c`
- Purpose: Socionext UniPhier SD/eMMC wrapper around the TMIO core, adding UniPhier-specific clocks/resets, voltage/UHS switching, syscon-backed mode control, and either internal or external DMA engines.
- Important symbols/config: `struct uniphier_sd_priv`, capability flags `UNIPHIER_SD_CAP_EXTENDED_IP` / `UNIPHIER_SD_CAP_BROKEN_DMA_RX`, two `tmio_mmc_dma_ops` implementations, `uniphier_sd_set_clock()`, `uniphier_sd_start_signal_voltage_switch()`, and `uniphier_sd_probe()`.
- Dependencies/integration: directly reuses `tmio_mmc_host_alloc()` / `tmio_mmc_host_probe()` from the TMIO core; also depends on DMAEngine, pinctrl, regmap/syscon, reset controls, clocks, and DT match data to select IP generation/quirks.
- Risks/study notes: internal DMA is deliberately restrictive (`max_segs = 1`, 8-byte alignment, RX disabled on broken variants); external DMA request failure falls back to PIO even for `-EPROBE_DEFER`; UHS support is optional and is disabled at probe if pinctrl/syscon setup fails.

## `sources/bpf-next/drivers/mmc/host/usdhi6rol0.c`
- Purpose: Renesas USDHI6ROL0 SD/SDIO host driver with its own request state machine, per-page PIO mapping/bounce logic, optional DMA via separate RX/TX DMA channels, SDIO IRQ support, and fixed timeout recovery.
- Important symbols/config: `struct usdhi6_host`, `enum usdhi6_wait_for`, state handlers `usdhi6_end_cmd()/usdhi6_read_block()/usdhi6_mwrite_block()` and IRQ pair `usdhi6_sd()`/`usdhi6_sd_bh()`; DMA setup is gated by `USDHI6_MIN_DMA=64`; fixed request timeout is `USDHI6_REQ_TIMEOUT_MS=4000`.
- Dependencies/integration: uses MMC core, regulators, DT parsing, pinctrl voltage-state switching, DMAEngine, and three named IRQs (`card detect`, `data`, `SDIO`); unlike TMIO-based drivers it owns the full sequencing logic itself.
- Risks/study notes: SG/page handling is the most delicate part of the file, especially cross-page blocks via `bounce_buf`; multi-block support is intentionally narrow (MMC multi-block requires `512`-byte blocks, SDIO extended multi-block only selected sizes); timeout handling is fixed-duration and explicitly compensates for possible DMA/PIO deadlocks rather than card-specific `busy_timeout`.

## `sources/bpf-next/drivers/mmc/host/ushc.c`
- Purpose: USB-attached SD host controller driver for CSR USHC v2 devices; implements a CBW/data/CSW protocol over URBs and only targets SDIO-capable version-2 hardware.
- Important symbols/config: vendor control requests `USHC_*`, packed protocol structs `ushc_cbw`/`ushc_csw`, `struct ushc_data`, request path `ushc_request()`, interrupt URB callback `int_callback()`, and power/clock/host-control helpers using USB control messages.
- Dependencies/integration: bound as a USB driver, not platform/MMIO; integrates with MMC core through `request`, `set_ios`, `get_cd`, and SDIO interrupt enable, while using bulk URBs for command/data/response and an interrupt URB for card/SDIO status.
- Risks/study notes: explicitly rejects `MMC_RSP_136` and limits the host to `max_segs = 1`, so only one SG element is supported; command-with-data requests are rejected below 6 MHz due to device FIFO limitations; `cbw->cmd_idx` is an 8-bit field but is assigned with `cpu_to_le16(req->cmd->opcode)`, which is suspicious/truncation-prone even if opcodes fit today.
