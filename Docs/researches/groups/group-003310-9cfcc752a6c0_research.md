## `sources/bpf-next/drivers/spi/spi-sifive.c`
- Purpose: SPI host-mode driver for SiFive controllers, using MMIO registers, optional DT tuning, and either polling or interrupt-completion for FIFO-sized bursts.
- Important symbols: `struct sifive_spi` tracks `regs`, `clk`, `fifo_depth`, `cs_inactive`, and `done`; `sifive_spi_prepare_message()` programs CS polarity/device selection and clock mode; `sifive_spi_prep_transfer()` sets `SCKDIV` and `FMT`; `sifive_spi_transfer_one()` pushes up to `fifo_depth` bytes per batch.
- Dependencies/config: relies on Linux SPI core callbacks (`prepare_message`, `set_cs`, `transfer_one`), DT properties `sifive,fifo-depth` and `sifive,max-bits-per-word`, clock API, IRQs, and OF match `sifive,spi0`.
- Integration role: exposes a generic SPI controller with single/dual/quad support flags, 8-bit-only transfers, GPIO chip-select handling, and suspend/resume via `spi_controller_suspend/resume`.
- Risks/study notes: transfer logic treats `t->len` as byte/word count and only supports 8-bit frames despite some format register generality; RX watermark is reprogrammed per burst but TX watermark remains fixed; CS-line auto-probe depends on writable/readable `CSDEF` behavior and may be platform-fragile.

## `sources/bpf-next/drivers/spi/spi-slave-mt27xx.c`
- Purpose: MediaTek SPI target/slave controller driver supporting FIFO transfers for small payloads and DMA for larger ones.
- Important symbols: `struct mtk_spi_slave` holds current transfer state and abort flag; compatibility data (`mt2712_compat`, `mt8195_compat`) set FIFO size and `must_rx`; `mtk_spi_slave_prepare_message()` configures CPOL/CPHA/MSB-LSB; `mtk_spi_slave_interrupt()` finalizes FIFO or DMA transfers and unmaps DMA.
- Dependencies/config: uses `spi_alloc_target()`, `target_abort`, runtime PM, DMA mapping APIs, platform IRQ, and OF compatibles `mediatek,mt2712-spi-slave` / `mediatek,mt8195-spi-slave`.
- Integration role: plugs into SPI target mode with `prepare_message`, `transfer_one`, `setup`, and target abort support; runtime PM gates the `spi` clock.
- Risks/study notes: DMA path writes `tx_dma`/`rx_dma` registers even when a direction buffer is absent, so correctness depends on controller semantics for zero/unused addresses; completion/error cleanup is split between transfer path and IRQ path, so abort and interrupt ordering are worth tracing.

## `sources/bpf-next/drivers/spi/spi-slave-system-control.c`
- Purpose: minimal SPI target handler that asynchronously receives a 16-bit command and triggers reboot/poweroff/halt/suspend actions.
- Important symbols: `CMD_REBOOT`, `CMD_POWEROFF`, `CMD_HALT`, `CMD_SUSPEND`; `struct spi_slave_system_control_priv` stores a persistent `spi_message`, single `spi_transfer`, and big-endian command buffer; completion callback decodes `cmd` then resubmits.
- Dependencies/config: depends on SPI target async API (`spi_async`, `spi_target_abort`), reboot/power APIs (`kernel_restart`, `kernel_power_off`, `kernel_halt`), and suspend API `pm_suspend(PM_SUSPEND_MEM)`.
- Integration role: acts as a simple target-side protocol consumer, continuously keeping one 2-byte receive transfer armed until removal or async failure.
- Risks/study notes: no authentication or rate limiting is present; command handling occurs directly in completion context and can power-cycle the system immediately; only `msg.status` errors terminate the loop.

## `sources/bpf-next/drivers/spi/spi-slave-time.c`
- Purpose: SPI target handler that returns the timestamp captured just before queuing the next async transfer, effectively reporting “time of previous message.”
- Important symbols: `struct spi_slave_time_priv` keeps a two-word big-endian transmit buffer; `spi_slave_time_submit()` fills `buf[0]` with seconds and `buf[1]` with microseconds using `local_clock()` and `do_div()`.
- Dependencies/config: uses SPI target async API, `local_clock()`, endian helpers, and a single persistent TX transfer.
- Integration role: continuously rearms a transmit-only target transfer so an external SPI master can sample host uptime without extra protocol framing.
- Risks/study notes: `local_clock()` is converted into 32-bit seconds plus 32-bit microseconds, so seconds truncate on long uptimes; data describes the previous submit time, not exact response-completion time.

## `sources/bpf-next/drivers/spi/spi-sn-f-ospi.c`
- Purpose: Socionext F_OSPI spi-mem controller driver implementing indirect read/write flows for single/dual/quad/octal flash operations.
- Important symbols: `struct f_ospi` stores MMIO base, clock, mutex; `f_ospi_prepare_config()` / `f_ospi_unprepare_config()` stop/restart internal clocks around reconfiguration; `f_ospi_config_indir_protocol()` maps `spi_mem_op` bus widths, dummy cycles, direction, and sizes into `OSPI_PROT_CTL_INDIR`; `f_ospi_exec_op()` dispatches to indirect read/write.
- Dependencies/config: integrates with `spi_controller_mem_ops`, `spi_mem_default_supports_op`, `devm_spi_alloc_host`, clock API, OF property `num-cs`, and `socionext,f-ospi`.
- Integration role: presents a flash-focused controller with per-operation frequency (`mem_caps.per_op_freq`), size adjustment to `OSPI_DAT_SIZE_MAX`, and serialized access via `mutex`.
- Risks/study notes: only SDR is programmed despite octal-capable mode fields; unsupported directions/bus widths log warnings but some paths continue; `f_ospi_disable_irq_status(ospi, ~irq_stat_en)` assumes broad writable mask semantics and deserves hardware-spec verification.

## `sources/bpf-next/drivers/spi/spi-sprd-adi.c`
- Purpose: Spreadtrum ADI bus controller driver exposing PMIC-style register reads/writes through the SPI framework, plus optional reboot/watchdog handling.
- Important symbols: `struct sprd_adi` holds controller base, slave virtual/physical windows, optional hwspinlock, and SoC-specific `sprd_adi_data`; `sprd_adi_read()` and `sprd_adi_write()` serialize access, validate register ranges, and use controller-specific readback checks (`sprd_adi_read_check_r2/r3`); `sprd_adi_restart()` programs PMIC watchdog reset reason and starts reset.
- Dependencies/config: depends on platform MMIO, optional hwspinlock, OF property `sprd,hw-channels`, restart handler registration, and SoC match data (`sc9860`, `sc9863`, `ums512`).
- Integration role: registers as a half-duplex SPI controller whose transfers are really register transactions against an attached PMIC/ADI fabric, not generic serial streams.
- Risks/study notes: transfer ABI is unusual: RX buffer must initially contain the register address and TX buffer must contain `[reg, val]`; correctness relies on lock discipline and address-window math; watchdog reset behavior is compiled around `CONFIG_SPRD_WATCHDOG`.

## `sources/bpf-next/drivers/spi/spi-sprd.c`
- Purpose: Spreadtrum SPI host controller driver supporting PIO and DMA, 3-wire and dual-TX modes, runtime PM, and per-transfer word delay.
- Important symbols: `struct sprd_spi` tracks mode, lengths, DMA channels, completion, and function pointers for 8/16/32-bit FIFO access; `sprd_spi_setup_transfer()` computes transfer granularity and selects accessors; `sprd_spi_txrx_bufs()` handles FIFO chunking; `sprd_spi_dma_txrx_bufs()` manages DMA plus IRQ completion.
- Dependencies/config: uses DMAengine, `dma_request_chan` with `"rx_chn"`/`"tx_chn"`, runtime PM/autosuspend, platform IRQ, three clocks (`spi`, `source`, `enable`), and OF match `sprd,sc9860-spi`.
- Integration role: exports `transfer_one`, `set_cs`, `can_dma`; DMA is used only when enabled and transfer length exceeds FIFO size.
- Risks/study notes: in `sprd_spi_probe()`, `sctlr->max_speed_hz` is set before `sprd_spi_clk_init()` populates `ss->src_clk`, so the initial limit may be derived from zero; DMA RX only guarantees full fragment multiples via DMA and drains the remainder in IRQ context, which is worth checking against controller framing rules.

## `sources/bpf-next/drivers/spi/spi-st-ssc4.c`
- Purpose: ST SSC4 SPI host driver using interrupt-driven FIFO servicing on older STMicroelectronics SSC blocks.
- Important symbols: `struct spi_st` tracks transfer pointers, `bytes_per_word`, remaining words, and a completion; `spi_st_setup()` programs baud, CPOL/CPHA, bit order, loopback, data width, and enables FIFOs; `spi_st_transfer_one()` optionally converts even-length 8-bit transfers into 16-bit transfers for efficiency; IRQ drains RX FIFO and refills TX FIFO.
- Dependencies/config: uses platform MMIO, `irq_of_parse_and_map`, runtime PM, GPIO descriptor chip select requirement, SSC clock `"ssc"`, and OF compatible `st,comms-ssc4-spi`.
- Integration role: plain SPI host with `setup` and `transfer_one`; runtime suspend disables clock and selects sleep pinctrl state.
- Risks/study notes: completion wait is unbounded; the 8-bit-even-length optimization mutates `SSC_CTL` temporarily and assumes byte pairing is safe for all devices; setup rejects devices without GPIO CS, so native CS is not used.

## `sources/bpf-next/drivers/spi/spi-stm32-ospi.c`
- Purpose: STM32 MP25 OCTOSPI spi-mem driver for indirect, memory-mapped, DMA, and automatic-polling flash operations.
- Important symbols: `struct stm32_ospi` stores register/MM windows, DMA channels, reset control, per-chip prescalers, mode state, and completions; `stm32_ospi_send()` is the core sequencer building `CR`, `DCR2`, `CCR`, `TCR`, `IR`, and optional `AR`; `stm32_ospi_xfer()` selects MMIO memcpy, DMA, or FIFO polling; `transfer_one_message()` converts generic SPI messages into spi-mem-like ops with dummy-byte merging.
- Dependencies/config: uses `spi_controller_mem_ops`, runtime PM, reset controller, optional reserved-memory mapping for direct reads, DMA `"rx"`/`"tx"`, GPIO CS descriptors, and DT compatible `st,stm32mp25-ospi`.
- Integration role: serves both spi-mem users and generic SPI messages on top of the same hardware sequencing, with mutex serialization around per-flash reconfiguration.
- Risks/study notes: generic `transfer_one_message()` only models dummy/data phases and does not populate opcode/address, so it is suitable only for constrained message patterns; `DCR2` prescaler update uses `|=` without clearing `DCR2_PRESC_MASK`, which looks suspicious for repeated reconfiguration.

## `sources/bpf-next/drivers/spi/spi-stm32-qspi.c`
- Purpose: earlier STM32 QSPI spi-mem driver for dual/quad/octal-like flash access, with indirect, memory-mapped, DMA, and automatic status polling support.
- Important symbols: `struct stm32_qspi` keeps flash-bank metadata, MM region, DMA channels, mode state, and lock; `stm32_qspi_send()` programs prescaler/flash select, DLR/CCR/AR, then performs DMA or polled data transfer and abort handling; `stm32_qspi_setup()` records per-flash prescaler and optionally enables dual-flash mode via `CR_DFM`.
- Dependencies/config: uses runtime PM, reset, DMA `"rx"`/`"tx"`, separate `"qspi"` and `"qspi_mm"` memory resources, GPIO descriptors for CS, and OF compatible `st,stm32f469-qspi`.
- Integration role: provides `spi_controller_mem_ops` plus a generic message path that merges dummy-byte transfers, similar to the newer OSPI driver but with older register layout.
- Risks/study notes: `stm32_qspi_get_mode()` collapses any `buswidth >= 4` to quad mode, so true octal signaling is not represented in CCR; abort/error handling is centralized and robust, but direct-message support has the same opcode/address limitations as the OSPI variant.

## `sources/bpf-next/drivers/spi/spi-stm32.c`
- Purpose: unified STM32 SPI controller driver covering F4/F7/H7/MP25 generations, host and optional device mode, IRQ/poll/DMA paths, and extensive per-compatible register abstractions.
- Important symbols: `struct stm32_spi_cfg` is the central per-compatible vtable; `struct stm32_spi` stores transfer state, DMA/MDMA resources, FIFO properties, and runtime configuration; `stm32_spi_transfer_one_setup()` computes communication mode, BPW, speed divisor, idleness, and word count; `stm32_spi_transfer_one_dma()` can chain RX DMA into MDMA using SRAM staging; `stm32_spi_prepare_msg()` applies CPOL/CPHA/LSB/CS-high/RDY.
- Dependencies/config: heavy use of SPI core (`optimize_message`, `prepare_message`, `unprepare_message`, target abort), DMAengine, optional SRAM `gen_pool`, runtime PM, optional reset, OF match data, and optional `spi-slave` DT property.
- Integration role: this is the main general-purpose STM32 SPI driver; compatible tables select register layout and behaviors for F4/F7/H7/MP25, including FIFO detection, BPW limits, TSIZE limits, and device-mode capability.
- Risks/study notes: code is abstraction-dense, so tracing a concrete SoC means following `cfg` function pointers first; DMA fallback-to-IRQ is intentional; MP25 “limited feature set” handling changes BPW and TSIZE semantics and is easy to miss.

## `sources/bpf-next/drivers/spi/spi-sun4i.c`
- Purpose: Allwinner sun4i/A10 SPI host controller driver using FIFO interrupts and runtime PM.
- Important symbols: `struct sun4i_spi` stores transfer buffers, remaining length, clocks, and completion; `sun4i_spi_transfer_one()` programs mode bits, clock divider, burst/xmit counters, seeds the TX FIFO, enables FIFO/complete interrupts, and waits for completion; IRQ handler services transfer-complete, RX FIFO 3/4-full, and TX FIFO 3/4-empty events.
- Dependencies/config: relies on two clocks (`ahb`, `mod`), MMIO registers, runtime PM callbacks, GPIO descriptor CS, and OF compatible `allwinner,sun4i-a10-spi`.
- Integration role: standard SPI host with manual CS control, 8-bit words only, and max transfer size constrained by 24-bit hardware counters.
- Risks/study notes: comments note a hardware quirk where filling the FIFO completely causes timeout, so the driver seeds only `FIFO_DEPTH - 1`; timeout computation is heuristic; controller uses manual CS and explicitly fixes inactive-CS polarity to avoid unwanted low-idle behavior.
