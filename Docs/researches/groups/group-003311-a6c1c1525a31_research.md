## `sources/bpf-next/drivers/spi/spi-sun6i.c`
- Purpose: Allwinner SPI master driver for several controller variants (`sun6i-a31`, `sun8i-h3`, `sun50i-r329`, `sun55i-a523`) with FIFO, interrupt, DMA, clock, reset, and runtime-PM support.
- Important symbols: `struct sun6i_spi_cfg` carries per-SoC differences (`fifo_depth`, `has_clk_ctl`, extra `mode_bits`); `struct sun6i_spi` stores controller state, DMA addresses, completions, and active buffers. Core flow is `sun6i_spi_transfer_one()`, with FIFO helpers `sun6i_spi_fill_fifo()` / `sun6i_spi_drain_fifo()` and IRQ handler `sun6i_spi_handler()`.
- Configuration details: register programming splits between global enable (`SUN6I_GBL_CTL_*`), transfer mode/CS (`SUN6I_TFR_CTL_*`), FIFO thresholds/reset, optional clock divider register (`SUN6I_CLK_CTL_REG`), and burst/xmit counters. Max transfer is `0xffffff - 1`.
- Dependencies/integration: plugs into `spi_controller` with `set_cs`, `transfer_one`, `max_transfer_size`, runtime PM, optional DMA channels `tx`/`rx`, device tree match data, clock/reset framework, and completion-based IRQ/DMA synchronization.
- Risks: DMA is enabled only when both DMA channels exist and transfer length exceeds FIFO depth, so capability is all-or-nothing. Timeout/error cleanup terminates DMA but otherwise largely relies on controller reset/FIFO reset per transfer. Dual/quad support is only exposed for R329/A523 configs via `mode_bits`.
- Study notes: good example of Linux SPI controller structure with a clean split between PIO and DMA paths, plus per-SoC clocking differences (`has_clk_ctl` vs sample-delay mode selection).

## `sources/bpf-next/drivers/spi/spi-sunplus-sp7021.c`
- Purpose: Sunplus SP7021 SPI controller driver supporting both host and target (`spi-slave`) modes from one platform driver.
- Important symbols: `struct sp7021_spi_ctlr` holds separate master/slave register windows, IRQs, completions, mode, and active TX/RX state. Host path is interrupt/FIFO driven (`sp7021_spi_host_transfer_one()` + `sp7021_spi_host_irq()`); target path is DMA-address based and half-duplex (`sp7021_spi_target_tx()` / `sp7021_spi_target_rx()`).
- Configuration details: `prepare_message` precomputes CPOL/CPHA/LSB/CS polarity into `xfer_conf`; `sp7021_spi_setup_clk()` derives a simple divider from the controller clock. Host transfers are chunked into `SP7021_SPI_DATA_SIZE` (255-byte) pieces with a 16-byte FIFO window.
- Dependencies/integration: uses `devm_spi_alloc_host()` or `devm_spi_alloc_target()`, runtime PM, reset/clock APIs, two named MMIO resources (`master`, `slave`), and two named IRQs (`master_risc`, `slave_risc`). Target mode manually maps transfer buffers with `dma_map_single()`.
- Risks: target mode only accepts pure TX or pure RX transfers and rejects full-duplex. Host transfer code assumes both `tx_buf` and `rx_buf` are valid when advancing chunk pointers, which is consistent with `SPI_CONTROLLER_MUST_RX | SPI_CONTROLLER_MUST_TX` but worth remembering. System resume calls `clk_prepare_enable()` without a visible matching disable in system suspend.
- Study notes: useful contrast between SPI host and SPI target integration in the kernel; the split master/slave register blocks are explicit in the driver design.

## `sources/bpf-next/drivers/spi/spi-synquacer.c`
- Purpose: Socionext Synquacer HS-SPI master driver with 8/16/24/32-bit word support, dual/quad bus widths, and FIFO/IRQ-driven transfers.
- Important symbols: `struct synquacer_spi` caches last applied bus settings (`cs`, `bpw`, `mode`, `speed`, `bus_width`, `transfer_mode`) to avoid unnecessary reprogramming. `synquacer_spi_config()` programs PCC/FIFO/DMSTART registers; `synquacer_spi_transfer_one()` manages a single transfer and completion wait.
- Configuration details: supports only half-duplex for wider-than-1-bit transfers; full duplex is explicitly rejected unless both RX/TX use 1-bit lanes. The driver opportunistically upgrades 8-bit aligned transfers to 32-bit access to improve FIFO efficiency.
- Dependencies/integration: uses SPI core `set_cs`/`transfer_one`, two IRQ lines (RX and TX), clock from DT or ACPI property (`socionext,ihclk-rate` fallback), optional DT booleans `socionext,set-aces` and `socionext,use-rtm`, plus runtime/system PM.
- Risks: transfer completion is asymmetric: TX waits for FIFO empty IRQ, RX waits for threshold/release IRQ then forcibly stops and flushes RX FIFO into a local scratch buffer. Unsupported BPW values fail at runtime in FIFO helpers rather than earlier in setup.
- Study notes: this driver is register-cache heavy and shows a common optimization pattern: avoid reprogramming hardware when transfer characteristics have not changed.

## `sources/bpf-next/drivers/spi/spi-tegra114.c`
- Purpose: NVIDIA Tegra114/124/210 SPI master driver with mixed PIO/DMA transfer engine, GPIO or hardware CS handling, per-device clock tap delays, and runtime PM.
- Important symbols: `struct tegra_spi_data` is the main state carrier: DMA channels/buffers, transfer cursors, cached command/timing registers, PM/reset resources, and current transfer metadata. High-level orchestration lives in `tegra_spi_transfer_one_message()`.
- Configuration details: transfer setup is split across `tegra_spi_setup_transfer_one()`, `tegra_spi_start_transfer_one()`, and helpers that choose packed vs unpacked mode, FIFO vs DMA, and dual vs single lane. `tegra_spi_set_hw_cs_timing()` maps `spi_delay` values into Tegra CS timing registers.
- Dependencies/integration: uses `spi_controller.transfer_one_message`, `setup`, `cleanup`, `set_cs_timing`, threaded IRQs, two coherent DMA buffers, named DMA channels `rx`/`tx`, reset control, runtime PM, and DT match data for SoC quirks (`has_intr_mask_reg`).
- Risks: the state machine is complex and split between hard IRQ, threaded IRQ, DMA callbacks, and message loop; timeout/error paths reset the controller and invalidate cached CS state. Packed/unpacked conversions are sensitive to `bits_per_word` and residual byte counts.
- Study notes: this is a strong reference for a full-featured Linux SPI master: per-transfer reconfiguration, DMA fallback thresholds, message-level CS policy, and robust recovery logic.

## `sources/bpf-next/drivers/spi/spi-tegra20-sflash.c`
- Purpose: NVIDIA Tegra20 serial-flash-oriented SPI controller driver using interrupt-driven CPU transfers only.
- Important symbols: `struct tegra_sflash_data` tracks command defaults, current transfer position, direction, and completion state. Main path is `tegra_sflash_transfer_one_message()` calling `tegra_sflash_start_transfer_one()` and `tegra_sflash_start_cpu_based_transfer()`.
- Configuration details: fixed tiny FIFO depth (`4` words), no DMA path, per-transfer clock rate adjustment, and manual programming of CPOL/CPHA/CS bits into a single `SPI_COMMAND` register. Runtime flow is chunked into FIFO-sized pieces via `tegra_sflash_calculate_curr_xfer_param()`.
- Dependencies/integration: integrates only as a SPI master with `transfer_one_message`; uses clock/reset APIs, runtime PM, a single IRQ, and OF matching for `nvidia,tegra20-sflash`.
- Risks: CPU/IRQ path is simpler but less scalable for large transfers. Some macros appear stale or inconsistent (`SPI_FIFO_EMPTY` references undefined `SPI_TX_EMPTY`/`SPI_RX_EMPTY` names in this visible file), suggesting legacy carryover even if unused.
- Study notes: compared with Tegra114/QSPI, this is a minimal older controller model: no DMA, smaller FIFO, and simpler message sequencing.

## `sources/bpf-next/drivers/spi/spi-tegra20-slink.c`
- Purpose: NVIDIA Tegra20/Tegra30 SLINK SPI master driver with both CPU and DMA transfer paths.
- Important symbols: `struct tegra_slink_data` mirrors the later Tegra SPI drivers: DMA channels/buffers, packed-mode bookkeeping, cached command registers, and threaded IRQ completions. `tegra_slink_prepare_message()` preloads mode/CS state; `tegra_slink_transfer_one()` executes one transfer at a time.
- Configuration details: packed mode is supported for 8/16-bit words; DMA/PIO selection is based on computed FIFO word count vs `SLINK_FIFO_DEPTH` (`32`). SoC data currently only exposes a `cs_hold_time` capability bit, though it is not visibly used in the shown code.
- Dependencies/integration: uses OPP rate scaling (`dev_pm_opp_set_rate(speed * 4)`), runtime PM, reset control, named DMA channels `rx`/`tx`, threaded IRQs, and OF match data for Tegra20 vs Tegra30.
- Risks: DMA error path in `handle_dma_based_xfer()` calls `reset_control_assert()` twice rather than assert/deassert, which looks suspicious in the visible code. Driver uses manual DMA buffer packing/unpacking and therefore is sensitive to BPW alignment logic.
- Study notes: this is effectively an older sibling of `spi-tegra114.c`, with similar architecture but different register layout and rate-control model.

## `sources/bpf-next/drivers/spi/spi-tegra210-quad.c`
- Purpose: NVIDIA Tegra QSPI controller driver for Tegra210+ families, supporting single/dual/quad lanes, PIO/DMA, combined-sequence flash-style operations, TPM wait-poll, ACPI/DT enumeration, and runtime PM autosuspend.
- Important symbols: `struct tegra_qspi` tracks cached registers, DMA resources, transfer cursors, dummy cycles, and SoC capabilities (`struct tegra_qspi_soc_data`). High-level message dispatch chooses between `tegra_qspi_combined_seq_xfer()` and `tegra_qspi_non_combined_seq_xfer()`.
- Configuration details: packed mode applies to 8/16/32-bit transfers with length > 3; larger transfers may use DMA if available. Combined-sequence mode maps SPI message phases to dedicated command/address/dummy/data hardware registers and is validated by `tegra_qspi_validate_cmb_seq()`. Different SoCs vary in external-DMA support, TPM support, combined-sequence support, and chip-select count.
- Dependencies/integration: uses SPI core `transfer_one_message` and `setup`, threaded IRQ only, DMA engine when external DMA exists, device reset API, ACPI and DT match tables, runtime PM with autosuspend, and SPI message flags like `dummy_data` plus mode bit `SPI_TPM_HW_FLOW`.
- Risks: this is the most stateful driver in the set; correctness depends on careful `curr_xfer` lifetime, IRQ timeout fallback (`tegra_qspi_handle_timeout()`), DMA map/unmap ordering, and combined-sequence validation. Some helper macros use mismatched parameter names (`QSPI_COMMAND_VALUE_SET(X)` / `QSPI_ADDRESS_VALUE_SET(X)`), though they are not used in the visible code.
- Study notes: strong reference for modern SPI NOR style controller support in the SPI core without relying exclusively on `spi-mem`; it also demonstrates defensive timeout recovery when IRQ delivery is delayed.

## `sources/bpf-next/drivers/spi/spi-test.h`
- Purpose: header defining the internal test descriptor format used by SPI self-test code.
- Important symbols: `struct spi_test` bundles a `spi_message`, up to four `spi_transfer`s, optional execution overrides (`run_test`, `execute_msg`), iteration controls for transfer length and buffer alignment, fill-pattern metadata, and elapsed timing.
- Configuration details: pseudo-address markers `RX_START`/`TX_START` and helpers `RX(off)`/`TX(off)` indicate logical test buffer positions before later translation. Fill strategies are enumerated as `FILL_*` constants, and length/alignment test presets are exposed via `ITERATE_LEN`, `ITERATE_MAX_LEN`, and `ITERATE_ALIGN`.
- Dependencies/integration: depends only on SPI core types here; external implementation is expected in `spi_test_run_test()`, `spi_test_execute_msg()`, and `spi_test_run_tests()`.
- Risks: the header assumes consumers understand the fake pointer encoding for TX/RX offsets; misuse outside the intended test harness would be unsafe. API is fixed-size and oriented around small transfer lists (`SPI_TEST_MAX_TRANSFERS` = 4).
- Study notes: useful for understanding how SPI controller test vectors are parameterized in-kernel, especially DMA alignment and partial-write validation patterns.

## `sources/bpf-next/drivers/spi/spi-ti-qspi.c`
- Purpose: TI QSPI master driver with classic SPI transfers plus optimized `spi-mem` read support through memory mapping and optional DMA memcpy from the mapped window.
- Important symbols: `struct ti_qspi` stores controller context cache, mapped window state, syscon-backed chipselect switch, DMA bounce buffer/channel, and current command/device-control words. `ti_qspi_exec_mem_op()` is the key `spi-mem` fast path; `ti_qspi_start_transfer_one()` handles regular SPI messages.
- Configuration details: regular transfers are half-duplex and manually emit command/data register writes using `qspi_write_msg()` / `qspi_read_msg()`. `spi-mem` fast path only supports reads with address bytes present and within the MMIO window; out-of-window reads fall back by returning `-EOPNOTSUPP`. Per-op frequency is advertised through `mem_caps.per_op_freq`.
- Dependencies/integration: integrates both `spi_controller` and `spi_controller_mem_ops`; uses runtime PM autosuspend, clock framework, optional syscon phandle `syscon-chipselects`, optional memory-mapped resource `qspi_mmap`, and DMA memcpy capability rather than slave DMA.
- Risks: fast path is read-only; writes and unsupported op shapes fall back outside this file. The regular message path serializes all work under `list_lock`, and memory-map enable/disable must track `current_cs` correctly to avoid stale chip-select routing.
- Study notes: good example of a hybrid SPI/QSPI flash controller that bridges traditional SPI transfers with `spi-mem`-style direct reads and DMA-assisted bounce buffering.

## `sources/bpf-next/drivers/spi/spi-tle62x0.c`
- Purpose: simple SPI client driver for Infineon TLE62x0 output driver chips, exposing GPIO-like control and diagnostic status through sysfs attributes.
- Important symbols: `struct tle62x0_state` holds the SPI device, mutex, GPIO count/state, and small TX/RX staging buffers. `tle62x0_write()` serializes the current output bitmap; `tle62x0_read()` issues a full-duplex diagnostic read; `tle62x0_status_show()` decodes 2-bit per-channel fault state.
- Configuration details: supports either 8 or 16 GPIO outputs depending on platform data (`struct tle62x0_pdata`). Sysfs files are hard-coded as `gpio1`..`gpio16` plus `status_show`.
- Dependencies/integration: this is a SPI peripheral driver, not a controller driver. It depends on platform data from `linux/spi/tle62x0.h`, sysfs device attributes, and synchronous SPI APIs (`spi_write`, `spi_sync`).
- Risks: interface is legacy-style sysfs and platform-data driven rather than DT/ACPI. `to_gpio_num()` can return `-1`, but callers do not visibly guard against that before shifting; in practice it depends on only registered attributes calling into it. `status_show` naming is unusual compared with typical `status`.
- Study notes: this file is structurally different from the others in the work item: it is a device/function driver sitting on SPI, not a SPI master/controller implementation.
