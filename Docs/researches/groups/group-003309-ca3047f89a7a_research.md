## `sources/bpf-next/drivers/spi/spi-rockchip-sfc.c`

- Purpose: SPI-mem-only driver for Rockchip Serial Flash Controller (SFC), aimed at NOR-style flash transactions through `spi_controller_mem_ops`.
- Important symbols/configuration: register map around `SFC_CTRL`, `SFC_CMD`, `SFC_DATA`, interrupt bits `SFC_IMR_*`/`SFC_RISR_*`, DMA threshold `SFC_DMA_TRANS_THRETHOLD`, max speed `SFC_MAX_SPEED`, autosuspend delay `ROCKCHIP_AUTOSUSPEND_DELAY`, per-controller state in `struct rockchip_sfc`.
- Core flow: `rockchip_sfc_exec_mem_op()` does runtime-PM acquire, optional per-op clock retune, `rockchip_sfc_adjust_op_work()` dummy-to-address workaround, `rockchip_sfc_xfer_setup()`, then either FIFO polling (`rockchip_sfc_xfer_data_poll()`) or DMA (`rockchip_sfc_xfer_data_dma()`), followed by `rockchip_sfc_xfer_done()`.
- Dependencies/integration: Linux SPI memory framework (`spi-mem.h`), runtime PM, common clock framework, DMA mapping APIs, platform IRQ, OF/ACPI clock-property split, pinctrl sleep/default state hooks.
- Notable hardware handling: version-aware clock doubling for `SFC_VER_8+`; v4+ uses `SFC_LEN_CTRL`/`SFC_LEN_EXT`; DMA buffer is a preallocated, permanently mapped bounce buffer sized by `max_iosize`.
- Risks: `rockchip_sfc_get_max_iosize()` always returns `SFC_MAX_IOSIZE_VER3` despite v4 constants existing; `rockchip_sfc_adjust_op_work()` casts away `const` and mutates the passed op; `rockchip_sfc_exec_mem_op()` ignores failures from `rockchip_sfc_xfer_setup()` because it always returns 0 today; `remove()` always unmaps/frees DMA resources without checking `use_dma`.
- Study notes: this driver is a good example of SPI-mem controller adaptation rather than generic `transfer_one`; pay attention to chipselect-specific register windows via `SFC_CS1_REG_OFFSET` and the dummy-cycle encoding rules.

## `sources/bpf-next/drivers/spi/spi-rockchip.c`

- Purpose: full Rockchip SPI controller driver for generic SPI traffic, supporting host and target modes, IRQ/PIO and DMA paths.
- Important symbols/configuration: large CTRLR0 bitfield model (`CR0_*`), FIFO/IRQ/DMA registers, version IDs `ROCKCHIP_SPI_VER2_TYPE1/TYPE2`, transfer cap `ROCKCHIP_SPI_MAX_TRANLEN`, autosuspend `ROCKCHIP_AUTOSUSPEND_TIMEOUT`, runtime state in `struct rockchip_spi`.
- Core flow: `rockchip_spi_transfer_one()` validates transfer, chooses word size and DMA usage, programs hardware with `rockchip_spi_config()`, then starts either IRQ-driven PIO (`rockchip_spi_prepare_irq()`) or DMA (`rockchip_spi_prepare_dma()`).
- Dependencies/integration: SPI core `transfer_one`, `set_cs`, `setup`, `handle_err`; DMAEngine slave SG APIs; runtime PM around CS assertion; OF properties like `spi-slave`, `num-cs`, `rx-sample-delay-ns`.
- Integration role: exposes native CS/GPIO-CS hybrid behavior, target abort support on capable hardware, optional active-high native CS for version-2 type-2 blocks, and per-transfer speed/bpw programming.
- Risks: DMA path assumes both DMA channels exist before enabling `can_dma`; target abort handling rewrites `xfer->len` to the received byte count, which consumers must tolerate; `rockchip_spi_set_cs()` uses runtime PM refcounting on CS edges, so mismatched CS sequencing would be sensitive.
- Study notes: key distinction from the SFC driver is that this is generic SPI, not SPI-mem-only; also note how RX threshold programming is shaped around hardware’s inability to change thresholds while enabled.

## `sources/bpf-next/drivers/spi/spi-rpc-if.c`

- Purpose: thin SPI-mem wrapper around the Renesas RPC-IF memory controller infrastructure, supporting manual ops plus direct-mapped reads/writes where hardware permits.
- Important symbols/configuration: translation helper `rpcif_spi_mem_prepare()`, op capability check `rpcif_spi_mem_supports_op()`, dirmap hooks in `rpcif_spi_mem_ops`.
- Core flow: convert `spi_mem_op` into `struct rpcif_op`, call shared RPC-IF helpers (`rpcif_prepare`, `rpcif_manual_xfer`, `rpcif_dirmap_read`, `xspi_dirmap_write`).
- Dependencies/integration: relies heavily on `<memory/renesas-rpc-if.h>` shared backend; SPI controller is created as a child wrapper using the parent device’s OF node and PM domain.
- Integration role: exposes the shared RPC-IF block as a single-chipselect SPI memory controller with half-duplex semantics and quad capabilities.
- Risks: strict width/address limits are hardcoded (`<= 4` bus width, `<= 4` address bytes); direct-mapped write is refused unless `rpc->xspi` is true; resume path ignores `rpcif_hw_init()` return value.
- Study notes: most substantive logic lives in the shared RPC-IF backend, not this file; this file’s main value is the SPI-mem API translation and feature gating.

## `sources/bpf-next/drivers/spi/spi-rspi.c`

- Purpose: multi-variant Renesas RSPI/QSPI driver covering legacy SH RSPI, RZ RSPI, and R-Car Gen2 QSPI through an ops table.
- Important symbols/configuration: large register/bit macro set, `struct spi_ops` variant hooks, per-variant ops instances `rspi_ops`, `rspi_rz_ops`, `qspi_ops`, DT match table selecting them.
- Core flow: `rspi_prepare_message()` computes shared message speed/mode state and programs hardware, variant-specific `transfer_one()` implementations perform PIO or DMA, `rspi_unprepare_message()` disables SPI and resets sequencer state.
- Dependencies/integration: SPI core prepare/unprepare hooks, runtime PM, optional reset control from DT, DMAEngine with SH-DMA compatibility helpers, GPIO/native CS via `use_gpio_descriptors`.
- Integration role: consolidates several related controllers under one driver by abstracting register programming and transfer strategy through `spi_ops`; QSPI mode additionally supports dual/quad sequencing with `qspi_setup_sequencer()`.
- Risks: DMA waits are short (`HZ`) and fall back only on setup failure, not runtime timeout; several transfer paths depend on FIFO trigger semantics and exact interrupt behavior; `qspi_setup_sequencer()` only supports up to `QSPI_NUM_SPCMD` mode changes per message.
- Study notes: study the variant split first: legacy RSPI uses `SPCR_TXMD`, RZ uses buffer control reset, QSPI adds mode-dependent sequencer programming and wider transfer semantics.

## `sources/bpf-next/drivers/spi/spi-rzv2h-rspi.c`

- Purpose: newer Renesas RSPI driver for RZ/V2H-family style hardware, supporting wider BPW range, dynamic clock-source selection, and DMA/PIO transfers.
- Important symbols/configuration: `struct rzv2h_rspi_info` per-compatible clock/fifo metadata, bitrate search helpers `rzv2h_rspi_find_rate_fixed()` / `_variable()`, runtime state in `struct rzv2h_rspi_priv`.
- Core flow: `rzv2h_rspi_prepare_message()` disables SPI, finds best clock parameters (`spr`, `brdv`, optional `pclk` vs `tclk` source), programs SPCR/SPCMD/FIFO thresholds, enables SPI; `rzv2h_rspi_transfer_one()` chooses DMA if mapping/channels allow, otherwise word-by-word PIO.
- Dependencies/integration: SPI core prepare/unprepare, DMAEngine SG, bulk clock acquisition, reset controls `presetn`/`tresetn`, OF match data providing chip-specific clock behavior.
- Integration role: this is a family-specific modernization compared with older `spi-rspi.c`, especially around dynamic parent-rate tuning and 4..32 bpw support.
- Risks: `RZV2H_RSPI_RX(readl, u8)` reads 32-bit and truncates to 8-bit, which is intentional-looking but worth verifying against bus semantics; DMA path disables RX IRQ globally around transfer; fallback depends on SPI core retrying when `transfer->error = SPI_TRANS_FAIL_NO_START`.
- Study notes: the most distinctive part is clock search. `rzv2h_rspi_setup_clock()` chooses between fixed and variable source clocks and stores the exact realized bitrate in `transfer->effective_speed_hz`.

## `sources/bpf-next/drivers/spi/spi-rzv2m-csi.c`

- Purpose: Renesas RZ/V2M CSI-based SPI controller driver, PIO-only in this file, supporting host and target modes with FIFO-trigger-driven transfers.
- Important symbols/configuration: CSI register block (`CSI_MODE`, `CSI_CLKSEL`, `CSI_CNT`, FIFO windows), FIFO size constants, error flags (`UNDERRUN_ERROR`, `OVERFLOW_ERROR`, timeout bits), state in `struct rzv2m_csi_priv`.
- Core flow: `rzv2m_csi_setup()` configures role/polarity/order/optional SS pin and performs software reset; `rzv2m_csi_transfer_one()` sets transfer mode and clock then runs `rzv2m_csi_pio_transfer()`, which chunks transfers into power-of-two FIFO-triggered batches.
- Dependencies/integration: SPI core generic transfer hooks, wait queues and IRQ completion style, clock/reset frameworks, DT property `spi-slave` and optional `renesas,csi-no-ss`.
- Integration role: uses CSI FIFO trigger levels as the pacing primitive instead of byte-by-byte polling; target abort wakes the waiter and terminates with `-EINTR`.
- Risks: only 8- and 16-bit words are supported; the driver manually writes FIFO level display registers to zero before transfer, assuming that is a valid way to clear state; no DMA path is present despite FIFO-based hardware.
- Study notes: the transfer granularity logic in `rzv2m_csi_calc_current_transfer()` is central. It deliberately limits full-duplex chunks to half FIFO depth to reduce overflow risk.

## `sources/bpf-next/drivers/spi/spi-s3c64xx.c`

- Purpose: Samsung/Exynos S3C64XX-family SPI controller driver with polling, IRQ-assisted PIO, and DMA, heavily parameterized by SoC-specific port config.
- Important symbols/configuration: large register model; `struct s3c64xx_spi_port_config` carries FIFO masks/depth, clocking quirks, loopback and 32-bit-I/O capabilities; runtime state in `struct s3c64xx_spi_driver_data`.
- Core flow: probe derives port config and FIFO characteristics, prepares clocks/PM/IRQ; `s3c64xx_spi_transfer_one()` reconfigures bpw/speed as needed, then picks DMA or segmented PIO/IRQ mode, waits for completion, and flushes FIFOs.
- Dependencies/integration: SPI core prepare/unprepare transfer hardware hooks, DMAEngine, runtime/system PM, DT parsing for `samsung,spi-src-clk`, `num-cs`, `fifo-depth`, per-device controller-data child node for feedback delay.
- Integration role: broad SoC coverage via config tables like `exynos850_spi_port_config`, `gs101_spi_port_config`; native CS behavior changes with `S3C64XX_SPI_QUIRK_CS_AUTO`; `clk_from_cmu` variants retune parent clocks instead of internal prescalers.
- Risks: transfer path temporarily mutates `xfer->len`/buffers for chunking and later restores them; DMA error path still uses deprecated `dmaengine_terminate_all`; PIO receive waits on FIFO fill assumptions that vary by FIFO depth and trigger configuration.
- Study notes: separate the static SoC config tables from the generic transfer engine. The table-driven differences explain most of the branching later in the file.

## `sources/bpf-next/drivers/spi/spi-sc18is602.c`

- Purpose: SPI host driver for NXP SC18IS602/602B/603 I2C-to-SPI bridge chips.
- Important symbols/configuration: fixed bridge buffer size `SC18IS602_BUFSIZ`, control-byte mode bits for CPHA/CPOL/LSB-first and clock divisors, runtime bridge state in `struct sc18is602`.
- Core flow: `sc18is602_transfer_one()` walks SPI transfers, coalesces adjacent TX-only segments into one bridge transaction, flushes on first RX / `cs_change` / end-of-message, and uses I2C send/recv plus `sc18is602_wait_ready()` polling to emulate SPI messages.
- Dependencies/integration: I2C core, SMBus byte-data write for bridge mode register, SPI controller `transfer_one_message`, optional reset GPIO, OF or platform data for `clock-frequency`.
- Integration role: each I2C message corresponds to one SPI CS assertion window, so the driver has to batch transfers carefully to preserve SPI message semantics.
- Risks: only 8-bit words are supported; maximum SPI payload per bridge transaction is small; readiness polling is coarse and based on failed I2C reads; no explicit runtime PM usage despite header includes.
- Study notes: `hw->buffer[0]` is the chip-select bitmap command byte, not payload. Read transfers are implemented by sending dummy bytes and then performing a follow-up I2C read.

## `sources/bpf-next/drivers/spi/spi-sg2044-nor.c`

- Purpose: SPI-mem NOR controller driver for Sophgo SG2044/SG2042 SPIFMC hardware.
- Important symbols/configuration: controller register block around `SPIFMC_CTRL`, `SPIFMC_TRAN_CSR`, FIFO port/level registers, chip-specific `struct sg204x_spifmc_chip_info` controlling optional `SPIFMC_OPT` usage and RX FIFO interrupt trigger level.
- Core flow: `sg2044_spifmc_exec_op()` locks the controller and routes addressless ops to `sg2044_spifmc_trans_reg()` or addressed ops to read/write/command helpers; reads are chunked into `SPIFMC_MAX_READ_SIZE` pieces and then FIFO-drained.
- Dependencies/integration: SPI memory framework only (`mem_ops.exec_op`), common clock, platform MMIO, simple mutex serialization.
- Integration role: specialized NOR-facing controller, not a generic SPI engine; supports dual/quad mode flags at controller registration level, though op validation is minimal in this file.
- Risks: `sg2044_spifmc_trans()` return value is ignored and `sg2044_spifmc_exec_op()` always returns 0, masking transfer failures; no `supports_op` callback, so unsupported op shapes are not screened here; bus-width bits are mostly initialized/cleared but not derived from `spi_mem_op`.
- Study notes: addressed reads/writes are FIFO-scripted transactions where command/address/dummy bytes are pushed into the FIFO before kicking `GO_BUSY`; register ops use a different path with optional FIFO flush suppression.

## `sources/bpf-next/drivers/spi/spi-sh-hspi.c`

- Purpose: simple SuperH HSPI controller driver with synchronous per-message PIO transfers and hardware-managed CS.
- Important symbols/configuration: minimal register set (`SPCR`, `SPSR`, `SPSCR`, `SPTBR`, `SPRBR`), RX-full status bit `RXFL`, per-device state in `struct hspi_priv`.
- Core flow: `hspi_transfer_one_message()` iterates transfers, reprograms hardware when CS is (re)asserted, sends each byte via `SPTBR`, waits for receive-ready, collects RX, and toggles CS around transfers based on `cs_change`.
- Dependencies/integration: SPI core `transfer_one_message`, common clock for divider search, runtime PM enabled at probe but no explicit runtime-PM calls in transfer path.
- Integration role: very small driver for byte-oriented SPI mode 0..3, with speed selection done by brute-force search over encoded divider values in `hspi_hw_setup()`.
- Risks: only 8-bit word transfers are exposed; timeout loops are fixed and short; controller setup is recomputed on each CS boundary rather than cached; no DMA/interrupt path.
- Study notes: useful as a compact example of “search best divider then do byte-at-a-time PIO.” `SPSCR` bit 6 is used for CS control.

## `sources/bpf-next/drivers/spi/spi-sh-msiof.c`

- Purpose: SuperH/Renesas MSIOF SPI driver supporting multiple SoC generations, host/target mode, wide bpw, GPIO/native CS, and DMA fallback to PIO.
- Important symbols/configuration: `struct sh_msiof_chipdata` for per-SoC capabilities, `struct sh_msiof_spi_priv` runtime state, clock/pin/mode programming helpers (`sh_msiof_spi_set_clk_regs`, `_set_pin_regs`, `_set_mode_regs`), DMA buffers/pages.
- Core flow: probe selects chipdata and DT/platform info, sets FIFO sizes, requests DMA if available, then `sh_msiof_transfer_one()` resets hardware, sets clock, tries DMA on larger transfers, otherwise uses FIFO PIO helpers through `sh_msiof_spi_txrx_once()`.
- Dependencies/integration: SPI core prepare/setup/transfer hooks, runtime PM, DMAEngine with SH-DMA compatibility, OF parsing for target mode/FIFO overrides/DTDL/SYNCDL, optional native CS polarity preinit in `sh_msiof_spi_setup()`.
- Integration role: high-featured Renesas SPI block abstraction; notable for packing narrow words into 32-bit DMA words with byte/word swapping and for supporting target abort.
- Risks: DMA uses full pages as bounce buffers and copies/narrow-word repacking on each segment; DTDL/SYNCDL validation is local and only warns; PIO path changes effective transfer granularity when `len % bytes_per_word` remains.
- Study notes: separate three concerns when reading: clock divisor programming, pin/mode register programming, and transfer engine selection. The driver is much easier to follow that way.

## `sources/bpf-next/drivers/spi/spi-sh-sci.c`

- Purpose: bitbanged SPI master built on SCI port pins by manually toggling SCSPTR bits.
- Important symbols/configuration: SCSPTR pin mapping macros (`PIN_SCK`, `PIN_TXD`, `PIN_RXD`), `struct sh_sci_spi`, four mode-specific bitbang tx/rx wrappers.
- Core flow: probe maps SCI register window, initializes pin state, sets up `spi_bitbang` callbacks; transfers are then handled by generic bitbang code using `setsck`, `setmosi`, `getmiso`, and optional platform chip-select callback.
- Dependencies/integration: SPI bitbang framework, architecture/platform-specific `struct sh_spi_info`, direct MMIO access to SCI port register.
- Integration role: software SPI fallback where SCI pins are repurposed as GPIO-like lines; chip-select is delegated to platform data callback.
- Risks: no runtime PM/IRQ/DMA, pure software timing; only whatever the bitbang framework can sustain; direct `ioremap`/`iounmap` rather than devm-managed mapping.
- Study notes: most of the actual clocking/data sequencing is in `spi-bitbang-txrx.h`; this file mainly binds hardware pin toggles to the generic bitbang engine.

## `sources/bpf-next/drivers/spi/spi-sh.c`

- Purpose: older SH SPI bus driver using FIFO + interrupt wakeups for TX-empty/RX-full events, with separate send and receive flows.
- Important symbols/configuration: compact register set `SPI_SH_CR1..CR5`, FIFO size `SPI_SH_FIFO_SIZE`, send/receive timeouts, runtime state in `struct spi_sh_data`.
- Core flow: `spi_sh_transfer_one_message()` clears CS, then for each transfer calls `spi_sh_send()` and/or `spi_sh_receive()`, both of which use wait queues fed by `spi_sh_irq()` setting cached CR1 status bits.
- Dependencies/integration: SPI core `transfer_one_message`, platform IRQ/MMIO resources; no DMA, clocks, or PM in this file.
- Integration role: basic legacy controller support with width-dependent register access (`IORESOURCE_MEM_8BIT` vs `IORESOURCE_MEM_32BIT`) and simple two-chipselect exposure.
- Risks: explicit call to `mesg->complete()` on error after `spi_finalize_current_message()` looks unusual and may duplicate completion behavior; lots of busy waiting and fixed timeouts; limited configurability and no per-transfer speed/mode handling beyond setup defaults.
- Study notes: this is a minimal/legacy design compared with newer Renesas drivers. The cached `ss->cr1` bits plus wait queue are the key synchronization mechanism.
