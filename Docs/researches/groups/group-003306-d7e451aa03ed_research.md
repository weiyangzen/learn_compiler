## `sources/bpf-next/drivers/spi/spi-mt65xx.c`

- Purpose: MediaTek SPI master driver with two execution models: normal SPI transfers (FIFO or DMA) and SPI-MEM support for newer IPM-style controllers.
- Important symbols/configuration: `struct mtk_spi_compatible` gates per-SoC behavior (`need_pad_sel`, `must_tx`, `enhance_timing`, `dma_ext`, `no_need_unprepare`, `ipm_design`); `struct mtk_spi` stores live transfer/DMA/QoS state; `mtk_spi_of_match[]` binds DT compatibles to those capability sets; `mediatek,pad-select` is required on pad-select variants.
- Dependencies: Linux SPI core, SPI-MEM (`spi_controller_mem_ops`), runtime PM, PM QoS, clk framework, DMA mapping/scatterlists, GPIO CS descriptors, threaded IRQ handling.
- Integration role: `mtk_spi_probe()` allocates/registers a `spi_controller`, wires `transfer_one`, `set_cs`, `can_dma`, message prepare/unprepare, and optionally `mem_ops`; runtime suspend/resume mainly gates clocks, while `prepare_message()` reprograms timing/mode before each message.
- Risks: behavior is highly SoC-dependent and register layouts diverge under `enhance_timing`/`ipm_design`; DMA path assumes scatterlist-backed buffers and splits transfers on packet-size boundaries; SPI-MEM path allocates/maps temporary buffers and depends on completion IRQ timing; timeout math in `mtk_spi_transfer_wait()` is heuristic.
- Study notes: focus first on `mtk_spi_hw_init()`, `mtk_spi_prepare_transfer()`, `mtk_spi_setup_packet()`, DMA/FIFO split, then `mtk_spi_mem_exec_op()` for the IPM-only SPI-MEM flow.

## `sources/bpf-next/drivers/spi/spi-mt7621.c`

- Purpose: MT7621 SPI controller driver for basic half-duplex transfers, optimized around flash-style command/read/write sequences.
- Important symbols/configuration: `struct mt7621_spi` keeps controller base, system clock, chosen speed, and `pending_write`; `MASTER_MORE_BUFMODE` and `MASTER_FULL_DUPLEX` reflect the hardware’s buffered/half-duplex model; native CS count is fixed at 2.
- Dependencies: SPI core, DT matching (`ralink,mt7621-spi`), enabled system clock, device reset API, memory-mapped register access.
- Integration role: probe sets up a half-duplex `spi_controller` with native CS handling; `prepare_message()` scans transfers to select the slowest speed, and `transfer_one()` dispatches to `mt7621_spi_read_half_duplex()` or `mt7621_spi_write_half_duplex()`.
- Risks: full-duplex is explicitly rejected because silicon behavior is unreliable; comments state only SPI mode 0 is trustworthy; command/data packing is byte-order sensitive (`swab32()` around opcode/data registers); controller buffer handling is small and stateful through `pending_write`.
- Study notes: the key quirk is that “opcode” and subsequent payload bytes share a small register window, so reads/writes are really custom half-duplex transactions rather than general SPI streaming.

## `sources/bpf-next/drivers/spi/spi-mtk-nor.c`

- Purpose: Dedicated MediaTek SPI-NOR controller driver exposing optimized SPI-MEM operations for common NOR read/program patterns plus a tiny generic-program path.
- Important symbols/configuration: `struct mtk_nor_caps` defines DMA address width and `extra_dummy_bit`; `mtk_nor_match_read()`/`mtk_nor_match_prg()` decide whether an op can use fast controller paths; `MTK_NOR_PP_SIZE`, `MTK_NOR_DMA_ALIGN`, and `MTK_NOR_BOUNCE_BUF_SIZE` shape transfer limits.
- Dependencies: SPI-MEM, runtime PM, multiple controller clocks (`spi`, `sf`, optional `axi`, `axi_s`), DMA mapping/coherent bounce buffer, optional IRQ completion for DMA reads.
- Integration role: probe registers a `spi_controller` with `mem_ops` and a generic `transfer_one_message()` fallback for very small custom program-style transactions; read/program ops are translated into DMA, buffered page program, unbuffered single-byte program, or PRG register sequences.
- Risks: hardware acceleration only covers narrow opcode/buswidth/dummy combinations; read DMA requires strict address/alignment handling and can bounce; write-buffer enable/disable state persists across ops; driver includes a one-shot retry after DMA read “bus glitch,” which hints at hardware fragility.
- Study notes: read the dispatch chain `supports_op()` -> `adjust_op_size()` -> `exec_op()` first; the file is mostly about deciding which controller engine applies to a given SPI-MEM op.

## `sources/bpf-next/drivers/spi/spi-mtk-snfi.c`

- Purpose: SPI-NAND controller driver layered on MediaTek NFI/SNFI hardware, translating between controller-interleaved page/FDM layout and Linux SPI-NAND page/OOB expectations, with integrated ECC-engine support.
- Important symbols/configuration: `struct mtk_snand_caps` captures sector/FDM/fifo geometry and bad-block-mark behavior; `struct mtk_snand_conf` stores current page format; `autofmt`, `bbm_swap`, and `empty_page_check` drive layout handling; `mtk_snand_mem_caps` advertises ECC-aware SPI-MEM support.
- Dependencies: SPI-MEM, NAND core, MediaTek NAND ECC engine (`of_mtk_ecc_get()`, `mtk_ecc_*`), DMA mapping, IRQ completion, DT-compatible SoC caps (`mt7622`, `mt7629`, `mt7986`).
- Integration role: registers both a SPI controller and a host hardware ECC engine; page-cache-like SPI-MEM ops go through `mtk_snand_read_page_cache()`/`mtk_snand_write_page_cache()`, while simpler commands fall back to SNFI MAC GPRAM transactions via `mtk_snand_mac_io()`.
- Risks: ECC parity bytes are intentionally inaccessible; correctness depends on the SPI-NAND core calling `prepare_io_req()`/`finish_io_req()` around page ops so `autofmt` and ECC config are set; BBM swapping for newer SoCs is subtle and BootROM-driven; supported page/oob sizes are constrained by hardcoded spare-size tables.
- Study notes: the large opening comment is essential; it explains why the driver has to de-interleave DMA data, mirror FDM into synthetic OOB, and swap bad-block markers.

## `sources/bpf-next/drivers/spi/spi-mux.c`

- Purpose: Virtual SPI controller that uses a Linux mux consumer to fan one parent SPI device out into multiple downstream “chip selects.”
- Important symbols/configuration: `struct spi_mux_priv` keeps the upstream `spi_device`, current mux state, and the child message callback/context that gets temporarily replaced; `SPI_MUX_NO_CS` marks uninitialized selection.
- Dependencies: SPI core async messaging, mux consumer API, parent SPI device/controller behavior.
- Integration role: `spi_mux_probe()` creates a new `spi_controller` whose `transfer_one_message()` selects the mux state, copies child bus settings onto the parent SPI device, swaps the message callback to `spi_mux_complete_cb()`, and submits the message upstream with `spi_async()`.
- Risks: callback/context/device rewriting is delicate and is why `must_async` plus `defer_optimize_message` are set; configuration changes only happen on CS changes, so stale parent settings would matter if that caching were wrong; this layer assumes mux select/deselect is enough to serialize downstream access.
- Study notes: there is no real SPI engine here; the file is an adapter that makes a mux look like extra chip selects to the SPI core.

## `sources/bpf-next/drivers/spi/spi-mxic.c`

- Purpose: Macronix MX25F0A SPI controller driver with SPI-MEM execution, direct-mapped linear accesses, optional DTR/octal support, and optional pipelined NAND ECC integration.
- Important symbols/configuration: `struct mxic_spi` holds clocks, mapped registers, optional linear `dirmap` window, and ECC wrapper state; `mxic_spi_mem_prep_op_cfg()` builds controller op descriptors; `mxic_spi_mem_caps` advertises DTR, ECC, `swap16`, and per-op frequency support.
- Dependencies: SPI/SPI-MEM, runtime PM, three clocks (`ps_clk`, `send_clk`, `send_dly_clk`), optional `dirmap` memory resource, Macronix NAND ECC helper APIs (`mxic_ecc_*`).
- Integration role: probe registers both normal SPI transfer support (`transfer_one`) and SPI-MEM hooks (`exec_op`, dirmap create/read/write); when a dirmap exists, large reads/writes can bypass manual FIFO polling and optionally feed data through a pipelined ECC engine.
- Risks: controller timing is sensitive to clock phase and input delay setup; direct mapping only works if the `dirmap` resource is present; protocol validation is fairly permissive and relies on hardware support; ECC integration is optional and coupled to an external host-hardware engine registration flow.
- Study notes: split the file into three concerns: clock/timing setup, SPI-MEM/IP data path, and ECC wrapper glue. The `swap16` handling affects how data-pass mode is configured.

## `sources/bpf-next/drivers/spi/spi-mxs.c`

- Purpose: Freescale MXS/i.MX23/i.MX28 SSP-based SPI host driver with mixed PIO/DMA data paths.
- Important symbols/configuration: `struct mxs_spi` wraps `struct mxs_ssp`, completion, and requested SCK rate; small transfers use `mxs_spi_txrx_pio()`, larger ones use `mxs_spi_txrx_dma()`; chip select encoding is done through SSP CTRL0 bits rather than a dedicated CS register.
- Dependencies: MXS/STMP SSP support, DMAengine plus MXS DMA flags, runtime PM, pinctrl, tracepoints, DT compatibles for `fsl,imx23-spi` / `fsl,imx28-spi`.
- Integration role: probe allocates a half-duplex SPI controller, requests one RX/TX DMA channel, resets the block, and registers `transfer_one_message()`; runtime/system PM mostly handle clocks and pinctrl state.
- Risks: DMA setup is nontrivial, especially for vmalloc’d buffers split by `PAGE_SIZE` and normal buffers split by `SG_MAXLEN`; error handling resets the SSP block after failures; only 8-bit words are exposed; transfer code toggles DMA enable and CS behavior dynamically per transfer.
- Study notes: the practical flow is `mxs_spi_transfer_one()` -> `mxs_spi_setup_transfer()` -> PIO/DMA helper. The PIO/DMA threshold (`len < 32`) is an empirical tuning choice documented in comments.

## `sources/bpf-next/drivers/spi/spi-npcm-fiu.c`

- Purpose: Nuvoton FIU SPI-MEM controller driver supporting UMA command mode and optional direct-mapped read/write windows.
- Important symbols/configuration: `struct npcm_fiu_info`/`struct fiu_data` define per-instance map size and CS count; `struct npcm_fiu_spi` caches direct-read config (`drd_op`), memory resource, regmap, clock, and `spix_mode`; `npcm_fiu_mem_ops` provides `exec_op` plus dirmap support.
- Dependencies: SPI-MEM, regmap-backed MMIO registers, optional syscon GCR fixup on NPCM7xx, clock API, reserved “memory” resource for direct mapping.
- Integration role: probe selects the FIU description by DT match plus alias ID, builds a regmap over the control window, enables the clock, and registers a SPI controller whose memory operations use either UMA register sequences or direct memory copies.
- Risks: generic `exec_op()` refuses `spix_mode` and addresses wider than 4 bytes; direct writes are effectively reserved for SPIX/direct-map workflows; `npcm_fiu_manualwrite()` keeps CS asserted across chunked UMA writes via `SW_CS`, so sequencing bugs would be costly; dirmap creation mutates global direct-read/direct-write controller state.
- Study notes: there are really two engines here: UMA for arbitrary small ops and direct mapping for bulk access. FIUX/SPIX mode changes the fast-path behavior materially.

## `sources/bpf-next/drivers/spi/spi-npcm-pspi.c`

- Purpose: Interrupt-driven peripheral SPI controller driver for NPCM SoCs, aimed at straightforward 8/16-bit transfers.
- Important symbols/configuration: `struct npcm_pspi` caches transfer parameters (`mode`, `bits_per_word`, `speed_hz`) to avoid redundant register programming; `NPCM_PSPI_CTL1` holds enable, mode, interrupt, and divider bits; even-length 8-bit transfers are promoted to 16-bit words.
- Dependencies: SPI core, clock API, reset control, MMIO/IRQ, DT matches for `nuvoton,npcm750-pspi` and `nuvoton,npcm845-pspi`.
- Integration role: probe maps registers, enables the clock, resets hardware, requests the IRQ, and registers a controller with `transfer_one` plus prepare/unprepare hardware hooks to toggle IRQ bits; transfers complete by interrupt and completion wait.
- Risks: no DMA or FIFO batching, so long transfers are fully interrupt-driven; RX path generates dummy writes to clock data in; transfer parameter caching means unexpected out-of-band register changes would not be noticed; timeout is fixed at 2s per transfer.
- Study notes: the driver is small enough to read linearly; the most important behavior is in `npcm_pspi_handler()`, which advances the transfer state machine one word at a time.

## `sources/bpf-next/drivers/spi/spi-nxp-fspi.c`

- Purpose: NXP FlexSPI controller driver for SPI-MEM devices, using dynamic LUT programming plus either IP FIFO access or AHB-mapped reads, with runtime PM and high-speed/DTR handling.
- Important symbols/configuration: `struct nxp_fspi_devtype_data` captures FIFO sizes, AHB buffer size, quirks, LUT count, and endianness; `nxp_fspi_prepare_lut()` builds the active command sequence into the last LUT slot; `FSPI_QUIRK_USE_IP_ONLY` and `FSPI_QUIRK_DISABLE_DTR` fence SoC-specific limitations.
- Dependencies: SPI-MEM, runtime PM, clocks, pinctrl, syscon/soc helpers for errata handling, completion IRQ, optional ACPI matching.
- Integration role: probe maps controller and memory windows, sets up clocks/PM, initializes the hardware in `nxp_fspi_default_setup()`, and registers a mem-only SPI controller; `exec_op()` selects the target chip/rate/mode, installs a LUT, then chooses AHB reads for larger reads or IP FIFO paths otherwise.
- Risks: DTR support is tightly constrained and effectively treated as 8D-8D-8D; data-size rules differ between TX FIFO, RX FIFO, and AHB paths; AHB reads are disabled on some SoCs/errata; controller state is reprogrammed when chip select, DTR mode, or max frequency changes, so race prevention relies on the mutex and runtime PM sequencing.
- Study notes: the core mental model is “one dynamic LUT entry plus two data paths.” Read `supports_op()`, `adjust_op_size()`, `prepare_lut()`, `select_mem()`, and `exec_op()` together; they define nearly all externally visible behavior.
