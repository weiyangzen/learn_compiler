## `sources/bpf-next/drivers/spi/spi-lantiq-ssc.c`
SPI host driver for Lantiq/Intel SSC blocks, with a dense register/bitfield map, variant descriptor `struct lantiq_ssc_hwcfg`, internal-CS handling through `GPOCON/FPGO`, FIFO helpers, and IRQ-driven transfer flow wired into `spi_controller` ops. Integration is via OF matches (`lantiq,*-spi`, `intel,lgm-spi`) plus an ordered workqueue that waits for `STAT.BSY` after the last FIFO IRQ; key study points are the distinct full-duplex vs RX-only paths (`rx_fifo_read_full_duplex()` vs `_half_duplex()`), while visible risks are spin/busy waits, raw `u8 *` to `u16/u32 *` casts, and legacy clock acquisition differences.

## `sources/bpf-next/drivers/spi/spi-ljca.c`
USB/auxiliary-bus SPI controller shim for Intel La Jolla Cove Adapter: it packetizes SPI traffic into LJCA protocol commands (`INIT`, `READ`, `WRITE`, `WRITEREAD`, `DEINIT`) using fixed 60-byte USB buffers and a small cached state (`speed`, `mode`). It registers a minimal `spi_controller` with only CPOL/CPHA support and splits transfers into `LJCA_SPI_MAX_XFER_SIZE` chunks; study the `indicator` bit packing and divider calculation in `ljca_spi_transfer_one()`, and note the fixed-buffer protocol assumptions and limited validation of returned payload length/content.

## `sources/bpf-next/drivers/spi/spi-lm70llp.c`
Very hardware-specific SPI bitbang host for the LM70 evaluation board over a parallel port, built around `spi_bitbang`, parport callbacks, and creation of a child SPI device with modalias `"lm70"`. Important symbols are the pin definitions (`SIO`, `nCS`, `SCLK`), inverted `getmiso()` semantics, and attach/detach flow through a singleton global `lm70llp`; the visible risks are the global single-instance design, the unimplemented `setmosi()` FIXME, and reliance on fixed external wiring/power-up behavior rather than probing.

## `sources/bpf-next/drivers/spi/spi-loongson-core.c`
Reusable Loongson SPI core implementation that exports `loongson_spi_init_controller()` and PM ops, handling register I/O, chip select, clock divider programming, message prepare/unprepare, and byte-wise polling transfers. It is the shared backend for both platform and PCI frontends; study `loongson_spi_update_state()` and the suspend/resume register save set, and note the visible cache-state risk that `loongson_spi_set_mode()` does `loongson_spi->mode |= spi->mode`, which can preserve stale mode bits across reconfiguration.

## `sources/bpf-next/drivers/spi/spi-loongson-pci.c`
Thin PCI wrapper around the Loongson core: enable device, map BAR0 with `pcim_iomap_region()`, then hand the register base to `loongson_spi_init_controller()`. Its integration role is primarily device-ID binding and PM hookup via `loongson_spi_dev_pm_ops`; study focus is small because almost all behavior lives in `spi-loongson-core.c`.

## `sources/bpf-next/drivers/spi/spi-loongson-plat.c`
Platform-driver wrapper for the same Loongson core, using `devm_platform_ioremap_resource()` and the OF compatible `"loongson,ls2k1000-spi"`. It contributes binding/PM integration only; all transfer semantics, constraints, and risks are inherited from the shared core.

## `sources/bpf-next/drivers/spi/spi-loongson.h`
Shared ABI/header for the Loongson SPI drivers: register offsets, bit definitions, persistent controller state in `struct loongson_spi`, and the exported init/PM declarations. Study this file first when tracing the core because cached register fields (`spcr`, `sper`, `spsr`, `para`, `sfcs`, `timi`) explain what suspend/resume and reconfiguration preserve.

## `sources/bpf-next/drivers/spi/spi-loopback-test.c`
In-kernel SPI test harness plus generic test executor: it defines a table of loopback/message-layout test cases, module parameters controlling execution, and exported helpers `spi_test_execute_msg()`, `spi_test_run_test()`, and `spi_test_run_tests()`. Its integration role is validation/regression of controller behavior across alignment, segmentation, delay, DMA-sized transfers, and loopback expectations; study `spi_test_translate()`, range checking, elapsed-time checking, and note that it mutates live transfer templates and is only safe against devices dedicated to this kind of test.

## `sources/bpf-next/drivers/spi/spi-lp8841-rtc.c`
Minimal platform SPI host for an LP-8841 RTC implemented by manual GPIO-like bitbanging over a memory-mapped byte register, with half-duplex only and strict mode requirements (`SPI_CS_HIGH | SPI_3WIRE | SPI_LSB_FIRST`). Important pieces are the state byte, `bitbang_txrx_be_cpha0_lsb()`, and the `transfer_one` split between write-only and read-only phases; visible risks are microsecond sleep-based timing, no full-duplex support, and dependence on a very narrow electrical/protocol model.

## `sources/bpf-next/drivers/spi/spi-mem.c`
Core SPI-memory framework shared by flash/EEPROM-like drivers: capability validation, DMA mapping helpers, controller fast paths through `mem_ops`, generic fallback via `spi_sync()`, direct-map descriptors, status polling, statistics, and SPI-mem driver registration shims. Study `spi_mem_exec_op()` and `spi_mem_dirmap_*()` first because they define the controller/upper-layer contract; notable constraints are DMA-able data buffers only, explicit stack-buffer rejection, extra locking/runtime-PM in `spi_mem_access_start/end()`, and bypass of controller `mem_ops` fast paths when CS is GPIO-controlled.

## `sources/bpf-next/drivers/spi/spi-meson-spicc.c`
Full-featured Amlogic Meson SPICC host with SoC-specific data tables, PIO transfers for 8/16/24/32-bit words, DMA mode for 64-bit words, optional pinctrl-based idle-state handling, and custom clock-tree registration layered on controller registers. Integration is via platform/OF binding plus IRQ completion flow; study `meson_spicc_setup_dma()`, the internal clock mux/divider builders, and `prepare_message()`, while visible risks include strict DMA preconditions (64-bit, duplex, size constraints), heuristic timeout math, and fairly stateful FIFO/reset sequencing.

## `sources/bpf-next/drivers/spi/spi-meson-spifc.c`
Regmap-based Amlogic SPI flash controller host that transfers through a 64-byte internal buffer, chunking larger `spi_transfer`s and toggling AHB mode around user transfers. Important symbols are `REG_USER*`, `REG_SLAVE`, `meson_spifc_txrx()`, and the runtime/system PM hooks; integration is as a generic `spi_controller` rather than SPI-mem-specific code, and study notes should include the fixed 8-bit BPW, one-chipselect model, and raw 32-bit buffer copies that assume compatible alignment/endianness.

## `sources/bpf-next/drivers/spi/spi-microchip-core-qspi.c`
Microchip coreQSPI driver that supports both SPI-mem operations (`mem_ops`, `per_op_freq`) and generic `spi_message` traffic, using a register-programmed frame engine, completion-driven IRQs, and an `op_lock` mutex. The critical study areas are `mchp_coreqspi_config_op()`, dual/quad mode selection in `mchp_coreqspi_set_mode()`/`supports_op()`, and the split between `exec_op()` and generic transfer hooks; visible risks are the unexplained `udelay(750)` in `unprepare_message()`, 256-byte capped mem-op payloads, and fairly intricate assumptions about how command/address/data phases map onto hardware “frames”.

## `sources/bpf-next/drivers/spi/spi-microchip-core-spi.c`
Newer Microchip CoreSPI controller driver for Motorola mode only, configured heavily from DT (`protocol-configuration`, fixed motorola mode, `frame-size`, `fifo-depth`, `ssel-active`) and implemented with synchronous FIFO write/read loops plus error IRQ handling. Its integration role is plain `spi_controller` service for the configurable IP block; study `mchp_corespi_setup()` and the DT checks first, and note the visible mismatch that the driver advertises `SPI_BPW_RANGE_MASK(4, 32)` but the probe explicitly only accepts 8-bit frame size and the transfer path is byte-oriented.

## `sources/bpf-next/drivers/spi/spi-mpc512x-psc.c`
SPI host using the MPC512x PSC peripheral in SPI mode, abstracting MPC5121 vs MPC5125 register layouts with `psc_addr()` and running transfers through FIFO fill/drain loops plus a TX-empty completion IRQ. Important symbols are `mpc512x_psc_spi_transfer_rxtx()`, controller-state caching in `struct mpc512x_psc_spi_cs`, and the GPIO-descriptor CS handling; visible risks are that data movement is byte-based despite rounded `bits_per_word`, RX completion depends on retry/sleep heuristics, and the controller-specific EOF behavior is intertwined with `cs_change`.

## `sources/bpf-next/drivers/spi/spi-mpc52xx-psc.c`
Older MPC52xx PSC-in-SPI-mode driver with a very similar structure to the MPC512x version but using a fixed `MCLK`, RX-ready/alarm interrupt wakeups, and a simpler register layout. Integration is via `transfer_one_message`, per-device controller state, and OF probe; study `mpc52xx_psc_spi_transfer_rxtx()` and `mpc52xx_psc_spi_port_config()`, and note the hardcoded clock assumptions plus byte-centric transfer logic despite a broader-looking BPW state field.

## `sources/bpf-next/drivers/spi/spi-mpc52xx.c`
Driver for the dedicated MPC52xx SPI block, built around a custom finite-state machine (`idle` / `transfer` / `wait`), a software message queue, optional IRQs or workqueue polling, and manual CS control via GPIO descriptors or register toggling. The main study value is architectural: `mpc52xx_spi_fsm_process()` shows how message sequencing, WCOL retry workarounds, delays, and chip-select lifetimes are coordinated; visible risks are its legacy `host->transfer` path, byte-at-a-time throughput, and direct use of `message->complete()` inside the FSM.

## `sources/bpf-next/drivers/spi/spi-mpfs.c`
Microchip PolarFire SoC SPI controller driver with direct CS mode, 32-frame FIFO, synchronous polling transfer loops, and mode/clock/frame-size programming split across `prepare_message()` and `transfer_one()`. Important details are deferred CS assertion through `pending_slave_select`, two clock-divider modes (`clk_mode`/`clk_gen`), and frame-size changes that temporarily disable the controller; visible risks are mostly in packing assumptions (`n_bytes = roundup_pow_of_two(...)`, so e.g. 24-bit transfers are moved as 4-byte units), while IRQs are only used for overflow/underrun detection rather than normal completion.
