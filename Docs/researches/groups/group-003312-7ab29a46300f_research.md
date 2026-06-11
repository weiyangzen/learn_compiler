## `sources/bpf-next/drivers/spi/spi-topcliff-pch.c`
- Purpose: PCI-backed SPI master for Intel EG20T / LAPIS ML7xxx PCH/IOH parts, split into a PCI driver that spawns one or more `pch-spi` platform devices and a platform SPI controller driver per channel.
- Important symbols/config: register map (`PCH_SPCR`, `PCH_SPBRR`, `PCH_SPSR`, FIFO/status masks), per-controller state in `struct pch_spi_data`, optional DMA state in `struct pch_spi_dma_ctrl`, global module param `use_dma`, PCI ID table carrying channel count in `driver_data`.
- Transfer path: `pch_spi_transfer()` enqueues `spi_message`s, `pch_spi_process_messages()` runs in workqueue context, selects chip, then uses either PIO (`pch_spi_set_tx()` + IRQ/wait in `pch_spi_set_ir()`) or DMA (`pch_spi_handle_dma()` + `pch_spi_start_transfer()`). IRQ handler services FIFO/finish in PIO mode and overrun/error handling.
- Dependencies/integration: SPI core (`spi_register_controller`), PCI core, shared IRQs, Linux DMAEngine with PCH-specific `pch_dma_slave`, platform bus as an internal layering mechanism, suspend/resume split between PCI-level PM and per-platform-device PM.
- Risks: `pci_iounmap()` is called on `data->io_remap_addr` after it was incremented by channel offset, so unmap uses a shifted pointer; `wait_event_interruptible_timeout(... msecs_to_jiffies(2 * HZ))` mixes jiffy-based and millisecond-based units; DMA SG prep/alloc failure paths are thin and can leak intermediate allocations; `pch_spi_setup_transfer()` sets `SPCR_LSBF_BIT` when `SPI_LSB_FIRST` is *not* set, which deserves hardware-bit verification.
- Study notes: this is an older queue/workqueue style SPI master rather than `transfer_one`; the PCI driver creates per-channel child devices, and most of the interesting behavior is in message splitting, FIFO thresholds, and the PIO/DMA dual path.

## `sources/bpf-next/drivers/spi/spi-uniphier.c`
- Purpose: platform SPI master for Socionext UniPhier SSI, supporting polling, IRQ-driven, and DMA-driven transfers with runtime selection by transfer size and DMA availability.
- Important symbols/config: `struct uniphier_spi_priv`, SSI register blocks (`SSI_CTL`, `SSI_CKS`, `SSI_TXWDS`, `SSI_FPS`, `SSI_SR`, `SSI_IE/IS/IC`, `SSI_FC`), helpers for mode/baud/word size, `bytes_per_word()`, FIFO depth `8`, poll timeout `200us`, transfer timeout `2000ms`.
- Transfer path: `uniphier_spi_transfer_one()` calls `uniphier_spi_setup_transfer()` then chooses DMA (`uniphier_spi_transfer_one_dma()`), IRQ (`..._irq()`), or polling (`..._poll()`). IRQ handler drains RX FIFO and refills TX FIFO; DMA callbacks finalize once TX and RX channels both finish.
- Dependencies/integration: SPI core `transfer_one` API, platform IRQ/clock/resource helpers, optional `dma_tx`/`dma_rx` channels named `"tx"`/`"rx"`, OF match `"socionext,uniphier-scssi"`.
- Risks: DMA eligibility depends on controller state cached in `priv->bits_per_word`, so ordering around `setup_transfer()` matters; CS polarity and manual CS control are multiplexed through `SSI_FPS`, so mode handling is easy to get wrong during changes; the driver caches mode/word-size/speed and only rewrites registers on change, so debugging mismatches requires watching `is_save_param`.
- Study notes: good example of a modern SPI master using `transfer_one`, `prepare/unprepare_transfer_hardware`, `handle_err`, and mixed poll/IRQ/DMA paths without a separate message queue worker.

## `sources/bpf-next/drivers/spi/spi-virtio.c`
- Purpose: virtio frontend SPI master that packages each SPI transfer into a virtqueue request described by `struct spi_transfer_head`/`spi_transfer_result` from `virtio_spi.h`.
- Important symbols/config: `struct virtio_spi_req` holds one synchronous request plus completion and payload pointers; `struct virtio_spi_priv` stores virtqueue and copied config-space capabilities (`mode_func_supported`, `max_freq_hz`); `VIRTIO_SPI_MODE_MASK` limits mode bits forwarded from the SPI core.
- Transfer path: `virtio_spi_transfer_one()` allocates one request, fills transfer metadata, converts Linux delays via `virtio_spi_set_delays()`, builds up to four scatterlists (head, optional TX payload, optional RX payload, result), submits with `virtqueue_add_sgs()`, kicks, then waits synchronously for `virtio_spi_msg_done()`.
- Dependencies/integration: virtio device config reads (`virtio_cread*`), a single virtqueue `"spi-rq"`, SPI core `transfer_one`, PM freeze/restore hooks that suspend the SPI controller then tear down/recreate virtqueues.
- Risks: only one transfer is allowed in flight and the implementation blocks per transfer; restore re-creates virtqueues but does not re-read config space, assuming capabilities are stable; error mapping is coarse (`PARAM_ERR` -> `-EINVAL`, everything else -> `-EIO`).
- Study notes: `virtio_spi_read_config()` translates virtio capability bits into `spi_controller` capability flags, including multi-bit TX/RX modes and `bits_per_word_mask`; the delay conversion code is one of the few places where Linux SPI timing semantics are explicitly mapped to a transport ABI.

## `sources/bpf-next/drivers/spi/spi-wpcm-fiu.c`
- Purpose: Nuvoton WPCM450 FIU SPI memory controller driver, focused on `spi-mem` operations via UMA (software-driven command engine) plus a memory-mapped direct-read window.
- Important symbols/config: FIU register byte offsets (`FIU_UMA_*`, `FIU_CFG`, `FIU_SPI_FL_CFG`), controller state `struct wpcm_fiu_spi`, op-shape dispatch table `wpcm_fiu_op_shapes[]`, direct-map limits `16 MiB` per CS / `64 MiB` total.
- Integration role: exposes only `spi_controller_mem_ops`; `supports_op()` filters to single-bit STR ops with controller-specific shapes, `exec_op()` dispatches to specialized handlers, `dirmap_create/read` expose the flash memory window for reads.
- Dependencies: clock framework, platform resources, optional syscon/regmap phandle `"nuvoton,shm"` for host-memory stalling, SPI memory core, OF match `"nuvoton,wpcm450-fiu"`.
- Risks: `wpcm_fiu_exec_op()` stalls host accesses before dispatch but does not unstall on the success path shown here; `wpcm_fiu_fast_read_match()` reports support for opcode `0x0b`, but `wpcm_fiu_fast_read_exec()` is a stub returning `-EINVAL`; several multi-step executors (`_4ba_exec`, `_rdid_exec`, `_dummy_exec`) ignore `wpcm_fiu_do_uma()` return codes and always return success.
- Study notes: the core design is “shape matching” for awkward controller semantics: normal ops, 4-byte address emulation, split RDID reads, and dummy-byte handling are all encoded as separate patterns.

## `sources/bpf-next/drivers/spi/spi-xcomm.c`
- Purpose: SPI master over an I2C bridge for the Analog Devices AD-FMCOMMS1-EBZ board, plus a one-line GPIO exported through gpiolib.
- Important symbols/config: command protocol bytes (`UPDATE_CONFIG`, `WRITE`, `GPIO_SET`), packed settings bits for mode/divider/length, fixed bridge clock `48 MHz`, controller-private `buf[63]` limiting transfers to 62 payload bytes.
- Transfer path: `spi_xcomm_transfer_one()` walks the message list, updates bridge config with `spi_xcomm_sync_config()`, toggles logical chip-select bits in the bridge, then does either `i2c_master_send()` for TX or `i2c_master_recv()` for RX. Driver is explicitly `SPI_CONTROLLER_HALF_DUPLEX`.
- Dependencies/integration: I2C client driver, SPI core `transfer_one_message`, optional gpiolib registration of a single output GPIO, no IRQ/DMA path.
- Risks: clock-divider bits are ORed into `settings` without first clearing `SPI_XCOMM_SETTINGS_CLOCK_DIV_MASK`, so speed changes can accumulate stale divider bits; bridge buffer size hard-limits individual transfers; no simultaneous TX/RX path exists.
- Study notes: CS lifetime is encoded in the bridge config rather than direct pin toggles, and RX transfers force a config sync with length before the I2C read because the remote endpoint needs to know how many SPI bytes to clock.

## `sources/bpf-next/drivers/spi/spi-xilinx.c`
- Purpose: host-mode Xilinx SPI controller driver built on `spi_bitbang`, supporting MMIO variants with little- or big-endian register access and optional IRQ acceleration.
- Important symbols/config: Xilinx SPI/IPIF register sets (`XSPI_*`, `XIPIF_*`), private `struct xilinx_spi`, runtime-detected `read_fn`/`write_fn` endianness helpers, `buffer_size` discovered by filling the TX FIFO at probe time.
- Transfer path: `spi_bitbang` callbacks implement chip select, per-transfer setup, and `xilinx_spi_txrx_bufs()`. Large transfers or forced mode use `TX_EMPTY` IRQ completion; small transfers poll status and drain RX FIFO directly.
- Dependencies/integration: platform driver, DT compatibles for AXI/XPS SPI IP, optional platform data for chipselect count/devices, `spi_new_device()` for pdata-described children, optional IRQ.
- Risks: TX/RX helpers cast byte pointers directly to `u16 *` / `u32 *`, so unaligned SPI buffers can be problematic; stall detection/recovery exists but only after polling suspicious status combinations; driver assumes fixed hardware clock because no software baud-rate control exists here.
- Study notes: endianness detection is done by writing `XSPI_CR_LOOP` before reset and rereading it; manual target selection uses the SSR register with inactive polarity tracked in `cs_inactive`.

## `sources/bpf-next/drivers/spi/spi-xlp.c`
- Purpose: Broadcom/Netlogic XLP platform SPI master with interrupt-driven FIFO transfers, per-CS register windows, and fixed 28-byte chunking to work around controller transfer limits.
- Important symbols/config: per-CS register layout via `SPI_CS_OFFSET`, command/status/interrupt/fifo registers, `struct xlp_spi_priv`, `XLP_SPI_XFER_SIZE` (`28` bytes), `XLP_SPI_FDIV_MIN/MAX`.
- Transfer path: `xlp_spi_transfer_one()` sets current CS and “continue CS” flag, then `xlp_spi_txrx_bufs()` splits large transfers into 28-byte blocks handled by `xlp_spi_xfer_block()`. Blocks prefill TX FIFO, start a command, wait for completion IRQ, and drain RX FIFO as interrupts arrive.
- Dependencies/integration: platform resources, IRQ, clock framework, SPI core `setup` + `transfer_one`, ACPI IDs `"BRCM900D"` / `"CAV900D"`.
- Risks: `struct xlp_spi_priv` stores `struct device dev` by value and later assigns `xspi->dev = spi->dev`, which copies a kernel device object instead of storing a pointer; `xlp_spi_xfer_block()` waits on `done` without a visible `reinit_completion()`, so repeated transfers depend on prior completion state; success/error contract is brittle because higher-level code treats any nonzero `xlp_spi_txrx_bufs()` return as failure.
- Study notes: mode programming is per-CS in `xlp_spi_setup()`, with CPOL/CPHA/CS polarity/LSB-first mapped into the controller config and an RX-capture quirk enabled at the fastest divider.

## `sources/bpf-next/drivers/spi/spi-xtensa-xtfpga.c`
- Purpose: minimal Xtensa FPGA SPI host built on `spi_bitbang`, write-only, with a tiny MMIO interface (`START`, `BUSY`, `DATA`) that shifts data out in 16-bit chunks.
- Important symbols/config: `struct xtfpga_spi`, `xtfpga_spi_txrx_word()` as the only active word-transfer callback, `SPI_CONTROLLER_NO_RX`, supported BPW range `1..16`, `BUSY_WAIT_US` polling budget.
- Integration role: platform driver with OF match `"cdns,xtfpga-spi"`, no explicit clock or IRQ management, only `SPI_MODE_0` word callback installed.
- Risks: partial words are accumulated in `xspi->data` and only flushed when `data_sz >= 16`; `chipselect()` merely resets `data_sz`, so a transfer ending with less than 16 pending bits appears to drop those bits; busy-wait timeout only warns via `WARN_ON_ONCE` and does not surface an I/O error.
- Study notes: this driver is intentionally tiny and transmit-only; it is useful mostly as a reference for how `spi_bitbang` can front extremely simple FPGA soft-IP, but its framing/flush behavior deserves close review.

## `sources/bpf-next/drivers/spi/spi-zynq-qspi.c`
- Purpose: Xilinx Zynq QSPI `spi-mem` driver using manual FIFO/IRQ sequencing for command, address, dummy, and data phases; supports per-op frequency selection.
- Important symbols/config: controller register map (`CONFIG`, `STATUS`, FIFO TXD variants, `LINEAR_CFG`), IRQ masks, `struct zynq_qspi`, FIFO depth `63`, RX threshold `32`, mem-only interface through `zynq_qspi_mem_ops`.
- Transfer path: `zynq_qspi_exec_mem_op()` asserts chip select, configures clock/mode via `zynq_qspi_config_op()`, then executes command/address/dummy/data as separate FIFO transactions, each waiting on `data_completion` signaled by `zynq_qspi_irq()`.
- Dependencies/integration: platform resources, `pclk` and `ref_clk`, OF property `num-cs`, SPI memory core, no generic `transfer_one` path.
- Risks: address-phase preparation writes into `xqspi->txbuf[i]`, but `txbuf` is not assigned to a dedicated address buffer in this function; after a command phase it points into prior storage, and with no command phase it may be uninitialized. That is the clearest correctness issue in the visible code. Timeouts set `err` but later phases can still run, which complicates failure handling.
- Study notes: this is a phase-by-phase FIFO driver rather than a descriptor engine; dual/quad capabilities are advertised through controller mode bits, but `supports_op()` only explicitly restricts address length to at most 3 bytes.

## `sources/bpf-next/drivers/spi/spi-zynqmp-gqspi.c`
- Purpose: Xilinx ZynqMP / Versal generic QSPI `spi-mem` driver using a command generator FIFO, optional RX DMA, runtime PM, and tap-delay tuning based on bus frequency.
- Important symbols/config: large GQSPI register set (`CONFIG`, `ISR/IER/IDR`, `GEN_FIFO`, DMA destination registers, tap-delay registers), `struct zynqmp_qspi`, `enum mode_type` (`IO` vs `DMA`), `qspi_platform_data` quirk flag for Versal tap-delay handling.
- Transfer path: `zynqmp_qspi_exec_op()` locks `op_lock`, configures speed, manually asserts/deasserts CS via GENFIFO setup/hold entries, and runs command/address/dummy/data phases. TX is CPU-pushed into TX FIFO; RX can use DMA for aligned buffers of at least 8 bytes, otherwise IO mode drains RX FIFO in IRQ context.
- Dependencies/integration: SPI memory core, DMA mapping API, PM runtime/system sleep, clock framework, firmware interface `zynqmp_pm_set_tapdelay_bypass()` for non-Versal tap-delay control, OF matches for `"xlnx,zynqmp-qspi-1.0"` and `"xlnx,versal-qspi-1.0"`.
- Risks: `zynqmp_qspi_init_hw()` programs CPHA/CPOL from `ctlr->mode_bits` (capabilities) rather than an actual device mode, and `zynqmp_qspi_config_op()` only updates speed, so clock phase/polarity handling is worth auditing; the partial-tail branch in `zynqmp_qspi_filltxfifo()` looks suspicious because `count` is incremented after zeroing `bytes_to_transfer`; there is no explicit `supports_op()` filter, so operation validation is mostly delegated to generic SPI-mem/core expectations and the execution path itself.
- Study notes: the core abstraction is GENFIFO programming plus a separate RX DMA engine. The driver also uses autosuspend and re-enables clocks in runtime resume, so power-management behavior is a first-class part of the implementation.
