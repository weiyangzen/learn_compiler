## `sources/bpf-next/drivers/spi/spi-dw-dma.c`
- Purpose: DMA backend for Synopsys DW SPI core, providing channel discovery, capability probing, setup/teardown, and DMA transfer execution for both Medfield-specific and generic DMAEngine environments.
- Important symbols: `dw_spi_dma_caps_init()` validates DMA directions and computes `dws->dma_sg_burst`/`dma_addr_widths`; `dw_spi_dma_maxburst_init()` programs `DW_SPI_DMARDLR`/`DW_SPI_DMATDLR`; `dw_spi_can_dma()` gates DMA use on transfer length and bus width; `dw_spi_dma_transfer_all()` vs `dw_spi_dma_transfer_one()` choose full-SG vs chunked SG handling.
- Dependencies: Linux DMAEngine APIs, PCI helpers for Medfield, completions, scatterlists, SPI delays, and DW core helpers/register macros from `spi-dw.h`.
- Integration role: installed through `dw_spi_dma_setup_mfld()` / `dw_spi_dma_setup_generic()`, which populate `dws->dma_ops`; higher-level DW SPI code then calls these ops for init, eligibility, transfer, and abort.
- Risks: completion is signaled either by IRQ path (`dw_spi_dma_transfer_handler`) or DMA callbacks depending on phase; misordered Rx/Tx startup can overflow Rx FIFO, which is why Rx is issued first and SG fallback exists; timeout logic depends on `effective_speed_hz` and controller status polling after DMA completion.
- Study notes: the SG workaround is the core subtlety here: if DMA hardware cannot traverse both SG lists in hardware, the driver slices both lists into synchronized one-entry transfers to prevent Tx from outrunning Rx.

## `sources/bpf-next/drivers/spi/spi-dw-mmio.c`
- Purpose: platform/MMIO wrapper around the DW SPI core, responsible for resource mapping, clocks/resets, runtime PM, and SoC-specific quirks or chip-select handling.
- Important symbols: `struct dw_spi_mmio` embeds `struct dw_spi`; `dw_spi_mmio_probe()` wires registers/IRQ/clocks/reset and calls `dw_spi_add_controller()`; vendor init hooks like `dw_spi_mscc_*_init()`, `dw_spi_elba_init()`, `dw_spi_pssi_init()`, `dw_spi_hssi_init()` customize `dws`.
- Dependencies: platform bus, clk/reset/regmap/syscon APIs, OF/ACPI match data, DW DMA setup helpers from `spi-dw.h`.
- Integration role: translates firmware match data into per-SoC initialization, then exposes a standard DW controller instance to the shared core.
- Risks: several SoCs override CS because native DW CS deasserts when TX FIFO empties; incorrect override timing breaks flash-style transfers. Quirked `fifo_len = 31` on Mount Evans IMC and Canaan K210 avoids documented FIFO corruption/overrun behavior.
- Study notes: this file is mostly glue; the most meaningful logic is the per-platform `set_cs` implementations and the probe/suspend/resume flow around `reset_control_*`, clocks, and `dw_spi_suspend_controller()` / `dw_spi_resume_controller()`.

## `sources/bpf-next/drivers/spi/spi-dw-pci.c`
- Purpose: PCI transport wrapper for the DW SPI core, handling BAR mapping, IRQ vectors, PCI-specific setup, and per-device descriptors.
- Important symbols: `struct dw_spi_pci_desc` carries `setup`, `num_cs`, `bus_num`, `max_freq`; `dw_spi_pci_mid_init()` derives clock from Medfield clock control MMIO and enables Medfield DMA; `dw_spi_pci_generic_init()` enables generic DMA.
- Dependencies: PCI core APIs, runtime PM, shared DW SPI core and DW DMA helpers.
- Integration role: converts matched PCI IDs into initialized `struct dw_spi` instances and registers them through `dw_spi_add_controller()`.
- Risks: MID clock frequency is derived via direct `ioremap()` of a fixed clock register; wrong bus numbering or descriptor data would miscompute speed. DMA strategy is descriptor-driven per platform.
- Study notes: Elkhart Lake uses static `max_freq = 100000000` and generic DMA; MID parts use legacy clock register scraping plus Medfield DMA filter logic from `spi-dw-dma.c`.

## `sources/bpf-next/drivers/spi/spi-dw.h`
- Purpose: shared DW SPI core header defining register map, bitfields, controller state, DMA ops contract, and inline MMIO helpers.
- Important symbols: `struct dw_spi` is the central runtime object; `struct dw_spi_dma_ops` is the pluggable DMA interface; helpers like `dw_spi_enable_chip()`, `dw_spi_reset_chip()`, and version/IP macros encapsulate low-level behavior.
- Dependencies: SPI core, scatterlists, completion/debugfs infrastructure, DMA types when enabled.
- Integration role: common ABI between DW core implementation and its MMIO/PCI/DMA frontends.
- Risks: `reg_io_width` affects `dw_read_io_reg()` / `dw_write_io_reg()` only, while many helpers use raw 32-bit accesses; callers must know which registers need width-aware access. `n_bytes` and FIFO-related fields drive DMA width and threshold decisions.
- Study notes: the capability bits `DW_SPI_CAP_CS_OVERRIDE` and `DW_SPI_CAP_DFS32`, plus `ip`/`ver`, are the main feature switches visible from this subset.

## `sources/bpf-next/drivers/spi/spi-ep93xx.c`
- Purpose: SPI controller driver for Cirrus EP93xx, with interrupt-driven PIO for small transfers and DMAEngine support for larger ones.
- Important symbols: `struct ep93xx_spi` tracks FIFO/DMA state; `ep93xx_spi_calc_divisors()` computes clock divisors; `ep93xx_spi_read_write()` is the core FIFO pump; `ep93xx_spi_dma_prepare()` builds SG tables, including zero-page substitution for missing buffers.
- Dependencies: platform resources, clk, DMAEngine, scatterlists, SPI controller callbacks.
- Integration role: standalone SPI master driver using `prepare_transfer_hardware`, `prepare_message`, `transfer_one`, and optional DMA channels `"rx"`/`"tx"`.
- Risks: DMA path depends on splitting transfers into `PAGE_SIZE` SG chunks because only one `zeropage` buffer exists for dummy RX/TX; if DMA setup fails it falls back to PIO. FIFO level is tracked in software to avoid RX overruns.
- Study notes: the IRQ handler aborts immediately on receive overrun, while normal completion is finalized through `spi_finalize_current_transfer()`. `bits_per_word > 8` is handled as 16-bit accesses only.

## `sources/bpf-next/drivers/spi/spi-falcon.c`
- Purpose: Lantiq Falcon serial-flash SPI controller driver specialized around flash command/address/dummy/data phases rather than generic full-duplex SPI.
- Important symbols: `falcon_sflash_xfer()` is a state machine over `BEGIN`/`END`, opcode, address, dummy, read, and write phases; `priv->sfcmd` caches command state across transfers in one SPI message.
- Dependencies: Lantiq SoC EBU register helpers (`ltq_ebu_*`, `ltq_sys1_w32_mask`), SPI message iteration, OF platform driver framework.
- Integration role: registers as a half-duplex SPI controller and translates SPI message sequences into serial-flash register operations.
- Risks: logic assumes upper layers structure transfers in flash-like phases; dummy bytes are recognized only if they are zero. Read path busy-waits on `SFSTAT_CMD_PEND` and errors on `SFSTAT_CMD_ERR`.
- Study notes: `transfer_one_message` is the primary abstraction here; there is no IRQ/DMA path. CS persistence is implemented via `SFCMD_KEEP_CS_KEEP_SELECTED` across transfer segments.

## `sources/bpf-next/drivers/spi/spi-fsi.c`
- Purpose: SPI controller driver layered over IBM FSI-attached SPI engines, programming an intermediate FSI2SPI bridge and a sequencer-based SPI engine.
- Important symbols: `fsi_spi_read_reg()` / `fsi_spi_write_reg()` serialize bridge access under `bridge->lock`; `fsi_spi_transfer_init()` ensures idle/clean state and programs clock config; `fsi_spi_transfer_one_message()` builds a compact sequencer program with `SPI_FSI_SEQUENCE_*` opcodes.
- Dependencies: FSI subsystem, OF child nodes, SPI controller APIs, jiffies-based polling.
- Integration role: a single FSI bridge device can expose multiple SPI controllers, one per available child node with its own `reg` base offset.
- Risks: hard transfer limits are enforced in software (`SPI_FSI_MAX_TX_SIZE = 40`, `SPI_FSI_MAX_RX_SIZE = 8`); transfer sequencing only supports TX-first, optional immediate RX or second TX. Status errors force a reset and return `-EREMOTEIO`/`-EIO`.
- Study notes: mux validation via `FSI_MBOX_ROOT_CTRL_8_SPI_MUX` is mandatory before using the bridge; the code is strongly sequencer-centric, not FIFO-centric.

## `sources/bpf-next/drivers/spi/spi-fsl-cpm.c`
- Purpose: CPM/QE buffer-descriptor transport support for Freescale SPI controllers, exported as reusable helpers for the main Freescale SPI driver.
- Important symbols: `fsl_spi_cpm_bufs()` maps transfer buffers to DMA, substitutes dummy TX/RX buffers, and starts BD-based transfer; `fsl_spi_cpm_irq()` advances chunked transfers; `fsl_spi_cpm_init()` allocates parameter RAM, buffer descriptors, and dummy DMA buffers.
- Dependencies: CPM/QE APIs, MURAM allocation, DMA mapping, shared `struct mpc8xxx_spi`.
- Integration role: optional CPM-mode backend called by `spi-fsl-spi.c` when controller flags indicate CPM/QE transport instead of CPU FIFO mode.
- Risks: 16-bit TX buffers are copied into temporary little-endian storage before DMA; callers must later unmap and, for RX, byte-swap 16-bit results back. Transfer chunk size is limited to `SPI_MRBLR` (`PAGE_SIZE`).
- Study notes: dummy RX buffer is globally shared with refcounting, which avoids per-controller allocation but makes lifetime management non-local.

## `sources/bpf-next/drivers/spi/spi-fsl-cpm.h`
- Purpose: small wrapper header exposing CPM helper entry points, with no-op stubs when `CONFIG_FSL_SOC` is disabled.
- Important symbols: exported helpers `fsl_spi_cpm_reinit_txrx`, `fsl_spi_cpm_bufs`, `fsl_spi_cpm_init`, `fsl_spi_cpm_free`, and completion/IRQ helpers.
- Dependencies: `spi-fsl-lib.h` for `struct mpc8xxx_spi`.
- Integration role: compile-time boundary letting the main Freescale SPI driver build regardless of CPM support.
- Risks: stubbed functions silently do nothing or return success, so correct feature gating depends on higher-level `flags` and Kconfig alignment.
- Study notes: header is purely interface glue; the real behavioral complexity lives in `spi-fsl-cpm.c`.

## `sources/bpf-next/drivers/spi/spi-fsl-dspi.c`
- Purpose: major Freescale/NXP DSPI controller driver supporting both XSPI/FIFO mode and DMA mode, including target mode on some SoCs.
- Important symbols: `struct fsl_dspi_devtype_data` selects transfer mode, FIFO size, and regmap layout; `dspi_setup_accel()` chooses packed transfer width conversions; `dspi_transfer_one_message()` handles chip-select semantics and dispatches to DMA or FIFO/IRQ/poll; DMA helpers build 32-bit PUSHR payloads.
- Dependencies: regmap, DMAEngine, clocks, platform IRQs, GPIO CS descriptors, SPI core/target APIs.
- Integration role: standalone DSPI controller with rich SoC match table, special handling for XSPI-capable parts and S32G variants.
- Risks: transfer packing is subtle: 8-bit or 16-bit logical words can be packed into 16/32-bit hardware words, changing CTAR/CTARE and host/device conversion callbacks. DMA mode always uses 32-bit DMA words containing command+data layout, so logical framing must match that abstraction.
- Study notes: `SPI_MCR_MTFE` is toggled as a performance/clocking quirk for S32G over 25 MHz; controller can run with IRQ or pure polling if no IRQ is available.

## `sources/bpf-next/drivers/spi/spi-fsl-espi.c`
- Purpose: Freescale eSPI master driver using message-level aggregation, FIFO interrupt servicing, optional RX-skip mode, and runtime PM.
- Important symbols: `fsl_espi_check_message()` enforces one speed/BPW across a message; `fsl_espi_check_rxskip_mode()` recognizes write-then-read flash-style messages; `fsl_espi_fill_tx_fifo()` / `fsl_espi_read_rx_fifo()` stream across transfers inside one combined transaction.
- Dependencies: OF resources, runtime PM, Freescale SoC clock query (`fsl_get_sys_freq()`), IRQ-driven FIFO access.
- Integration role: exposes one logical SPI transfer path that can collapse multiple `spi_transfer`s into one hardware transaction via `SPCOM_TRANLEN`.
- Risks: RX-skip mode is constrained to exactly two transfers and the skipped prefix must fit in TX FIFO. Driver rejects mixed BPW/speed within a message and limits total frame length to `SPCOM_TRANLEN_MAX`.
- Study notes: endianness/bit-order handling is explicit via `swab` for LSB-first words wider than 8 bits; message delays are merged by taking the maximum delay across transfers.

## `sources/bpf-next/drivers/spi/spi-fsl-lib.c`
- Purpose: shared helper library for Freescale SPI/eSPI drivers, mostly buffer accessor generation and common probe/platform-data setup.
- Important symbols: generated `mpc8xxx_spi_{tx,rx}_buf_{u8,u16,u32}` helpers; `mpc8xxx_spi_probe()` initializes `struct mpc8xxx_spi`; `of_mpc8xxx_spi_probe()` derives `fsl_spi_platform_data` from DT properties and SoC clock sources.
- Dependencies: platform data types, OF, optional Freescale SoC clock APIs.
- Integration role: common substrate used by `spi-fsl-spi.c` and CPM helpers to avoid duplicating buffer access and probe setup.
- Risks: DT `"mode"` strings drive behavior flags (`cpu-qe`, `qe`, CPM1/CPM2 fallback), so firmware mismatch directly changes transport behavior.
- Study notes: this file is lightweight but central: it standardizes how `struct mpc8xxx_spi` gets populated before the transport-specific code takes over.

## `sources/bpf-next/drivers/spi/spi-fsl-lib.h`
- Purpose: shared data-structure and helper declarations for Freescale SPI/eSPI code.
- Important symbols: `struct mpc8xxx_spi` stores transport state, DMA addresses, function pointers for word marshaling, and CPM-specific fields; `struct spi_mpc8xxx_cs` stores per-device mode/shift/accessor state.
- Dependencies: low-level I/O helpers and optional CPM/QE fields under config guards.
- Integration role: common private ABI across `spi-fsl-spi.c`, `spi-fsl-cpm.c`, and the library implementation.
- Risks: many behavior switches are encoded in `flags`; consumers must keep `get_rx`/`get_tx` and `rx_shift`/`tx_shift` coherent when changing word size or transport mode.
- Study notes: the inline register helpers are always big-endian, matching the Freescale register blocks in this subset.

## `sources/bpf-next/drivers/spi/spi-fsl-lpspi.c`
- Purpose: NXP/Freescale LPSPI driver for i.MX7ULP/i.MX93/S32G, supporting host and target modes, PIO and DMA, runtime PM, and dynamic clocking.
- Important symbols: `struct lpspi_config` captures per-transfer programming state; `fsl_lpspi_set_bitrate()` computes `CCR` and effective speed; `fsl_lpspi_prepare_message()` preconfigures controller and DMA choice; `fsl_lpspi_transfer_one()` dispatches to `fsl_lpspi_dma_transfer()` or `fsl_lpspi_pio_transfer()`.
- Dependencies: runtime PM, dual clocks (`per`/`ipg`), DMAEngine, platform IRQ, SPI target APIs.
- Integration role: full-featured SPI controller driver using standard `prepare_transfer_hardware`, `prepare_message`, `transfer_one`, and `target_abort`.
- Risks: DMA is allowed only for 1/2/4-byte words; target mode uses interruptible waits and explicit abort completion signaling. `effective_speed_hz` is derived from integer divider search and may differ from requested speed.
- Study notes: `is_only_cs1` is a device-tree quirk forcing hardware CS selection 1 regardless of logical chip select; i.MX93 limits prescaler via devtype data because of ERR051608.

## `sources/bpf-next/drivers/spi/spi-fsl-qspi.c`
- Purpose: Freescale/NXP QuadSPI SPI-mem controller driver using controller LUTs, IP commands, and AHB-mapped reads.
- Important symbols: `fsl_qspi_supports_op()` validates bus width, dummy cycles, LUT budget, and FIFO/AHB size constraints; `fsl_qspi_prepare_lut()` rewrites LUT entry 15 per operation; `fsl_qspi_exec_op()` chooses AHB read vs IP command path.
- Dependencies: SPI-mem framework, clock/reset APIs, PM QoS for wait-mode quirk, MMIO/IRQ.
- Integration role: exposes only `spi_controller_mem_ops`; this is a flash-oriented controller, not a generic SPI message engine.
- Risks: several SoC quirks materially affect correctness: endian swapping, 4x internal clock requirement, minimum TXFIFO fill, base-address handling, TDH clearing, and clock-disable avoidance. AHB buffer invalidation after writes/offset changes is mandatory to avoid stale reads.
- Study notes: address bytes are encoded into LUT via repeated `LUT_MODE` entries instead of `LUT_ADDR`, because `LUT_ADDR` is documented here as unreliable in some cases.

## `sources/bpf-next/drivers/spi/spi-fsl-spi.c`
- Purpose: primary Freescale SPI controller driver for classic MPC8xxx-style blocks, with CPU FIFO mode, CPM/QE BD mode, GRLIB variant support, and optional legacy platform registration.
- Important symbols: `fsl_spi_setup_transfer()` computes `SPMODE` and CPU-mode word marshaling; `fsl_spi_prepare_message()` rewrites large 8-bit CPU-mode transfers to 16/32-bit words for interrupt reduction; `fsl_spi_bufs()` dispatches to CPM or CPU data path; `fsl_spi_irq()` routes to `fsl_spi_cpm_irq()` or `fsl_spi_cpu_irq()`.
- Dependencies: shared Freescale SPI library/header, CPM helpers, OF/platform driver plumbing, optional SoC-specific boot CS register access.
- Integration role: top-level controller driver that combines common setup from `spi-fsl-lib.c` with transport-specific behavior from `spi-fsl-cpm.c`.
- Risks: message preparation can mutate `t->bits_per_word`, which is an optimization but also a semantic transformation. CPM mode rejects some LSB-first wider-than-8-bit cases and may coerce 16/32-bit transfers to 8-bit handling. Mode changes temporarily disable SPI and may glitch clocks, which is why speed changes inside a message are rejected.
- Study notes: GRLIB support is not just matching; it has separate shift rules, capability probing, native CS control, and maximum BPW detection.

## `sources/bpf-next/drivers/spi/spi-fsl-spi.h`
- Purpose: register layout and bitfield definitions for the classic Freescale SPI controller and the GRLIB variant.
- Important symbols: `struct fsl_spi_reg` maps controller registers including GRLIB-only `cap` and `slvsel`; `SPMODE_*`, `SPIE_*`, `SPIM_*`, and `SPCAP_*` macros drive most of `spi-fsl-spi.c`.
- Dependencies: none beyond basic types; used by main driver and CPM helpers.
- Integration role: hardware contract for the classic Freescale SPI path.
- Risks: `SPMODE_LEN(x)` encoding uses `0` to represent 32-bit words in driver logic, so callers must normalize BPW carefully before programming.
- Study notes: `SPMODE_INIT_VAL` hardcodes a conservative default mode; GRLIB capability fields are only meaningful when the matched device type selects that path.
