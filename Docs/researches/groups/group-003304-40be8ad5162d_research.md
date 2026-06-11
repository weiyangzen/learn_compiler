## `sources/bpf-next/drivers/spi/spi-geni-qcom.c`
- Purpose: Qualcomm GENI/QUP SPI controller driver supporting host and target mode, with three transfer paths: SE FIFO, SE DMA, and GPI DMA.
- Important symbols/config: `struct spi_geni_master` holds GENI state, cached mode/CS/clock parameters, DMA channels, and timeout completions. `spi_geni_init()` selects protocol/mode and firmware path, `setup_se_xfer()` programs SE transfers, `setup_gsi_xfer()` builds GPI DMA descriptors, and `geni_spi_isr()` finalizes FIFO/DMA work. Runtime/system PM use OPP + ICC bandwidth voting.
- Dependencies/integration: built on `geni-se` helpers, DMAEngine/QCOM GPI DMA, OPP, runtime PM, interconnect bandwidth APIs, and the SPI core callbacks (`prepare_message`, `transfer_one`, `handle_err`, `target_abort`).
- Risks: timeout recovery is intricate and stateful (`abort_failed`, cancel/abort/reset completions); multi-entry SGs force FIFO fallback; non-byte-aligned word lengths rely on `get_xfer_len_in_words()` and packing setup being exact or transfers can complete “prematurely”; mode changes and IRQ ordering are lock-sensitive.
- Study notes: good reference for mixed FIFO/DMA SPI implementations, explicit chipselect demux programming, and how Linux SPI host drivers gate future transfers after incomplete aborts.

## `sources/bpf-next/drivers/spi/spi-gpio.c`
- Purpose: generic GPIO bitbanged SPI host for systems without usable native SPI hardware.
- Important symbols/config: `struct spi_gpio` stores GPIO descriptors and `spi_bitbang`. `setsck()`, `setmosi()`, `getmiso()` are the low-level pin hooks; `spi_gpio_txrx_word_mode{0..3}()` and `spi_gpio_spec_txrx_word_mode{0..3}()` select CPOL/CPHA and LSB/MSB paths; `spi_gpio_chipselect()`, `spi_gpio_set_direction()`, and `spi_gpio_set_mosi_idle()` handle CS and 3-wire turnaround.
- Dependencies/integration: wraps the SPI bitbang framework, GPIO descriptor API, firmware node or platform-data based CS discovery, and registers as a normal SPI controller.
- Risks: no real clock-rate control (`spidelay()` is empty), so achievable speed is CPU/GPIO overhead bound; 3-wire direction changes can be electrically sensitive; missing MOSI/MISO is supported only through controller flags and specialized callbacks.
- Study notes: this is mostly glue around `spi_bitbang`; the separate “spec” tx/rx callbacks exist to let the compiler optimize out flag checks when TX/RX capability is fixed.

## `sources/bpf-next/drivers/spi/spi-gxp.c`
- Purpose: HPE GXP SPI flash interface driver exposing only `spi-mem` operations, not generic SPI message transfers.
- Important symbols/config: `struct gxp_spi` owns three MMIO regions (`reg_base`, `dat_base`, `dir_base`); `gxp_spi_read_reg()`/`write_reg()` issue register-style opcode transactions; `gxp_spi_read()` uses direct-mapped flash reads; `gxp_spi_write()` performs bounded buffered writes (`SPILDAT_LEN` cap). `gxp_spi_set_mode()` switches controller mode.
- Dependencies/integration: uses `spi_mem` controller ops (`exec_op` only), device-tree match data (`gxp_spi_data`), and per-chipselect state in `gxp_spi_chip`.
- Risks: `gxp_spi_write()` truncates each op to `SPILDAT_LEN` bytes and assumes upper layers split larger writes; direct reads offset CS0 by `0x4000000`; mode bits are effectively zero for current match data, so the implementation is narrowly tailored to flash memory use.
- Study notes: useful example of a minimal `spi-mem` host where address-bearing reads bypass command engines via a direct window.

## `sources/bpf-next/drivers/spi/spi-hisi-kunpeng.c`
- Purpose: HiSilicon Kunpeng SPI controller driver for generic SPI transfers using IRQ-driven FIFO I/O.
- Important symbols/config: `struct hisi_spi` tracks MMIO, FIFO depth, live tx/rx pointers, and debugfs state; `struct hisi_chip_data` caches per-device control bits and derived divisors. `hisi_calc_effective_speed()` computes `(1 + div_post) * div_pre`, `hisi_spi_transfer_one()` programs `CR`, primes transfer state, and enables IRQs, and `hisi_spi_irq()` drains RX / refills TX until completion.
- Dependencies/integration: uses firmware properties `spi-max-frequency` and optional `num-cs`, debugfs register dump support, and the SPI core’s `setup`, `cleanup`, `transfer_one`, and `handle_err` hooks.
- Risks: transfer sizing assumes `len` is divisible by the active frame width (`tx_len = len / n_bytes`); overflow handling is coarse (`-EIO` + finalize); timeout/error recovery just disables the controller then sleeps 10 ms to let a racing IRQ finish.
- Study notes: good compact example of per-device cached control words and divisor decomposition, plus debugfs register exposure for bring-up.

## `sources/bpf-next/drivers/spi/spi-hisi-sfc-v3xx.c`
- Purpose: HiSilicon v3xx SPI NOR flash controller driver implementing `spi-mem` operations for standard/dual/quad flash access.
- Important symbols/config: `struct hisi_sfc_v3xx_host` tracks register base, IRQ/completion, address mode, and command buffer size. `hisi_sfc_v3xx_io_modes` maps SFDP x-y-z buswidth tuples to controller encodings; `adjust_op_size()` enforces aligned bounded transfers; `supports_op()` validates buswidths and address width; `generic_exec_op()` optionally uses IRQ completion, command/data buffer helpers, and `start_bus()`.
- Dependencies/integration: integrates as a `spi_controller_mem_ops` provider; relies on ACPI IDs and DMI quirks to set `buswidth_override_bits` on specific Huawei systems.
- Risks: controller address width must match hardware global config exactly; data buffer accesses require 32-bit-safe packing/unpacking; IRQ path sets a stack completion pointer and synchronizes IRQ afterward, so sequencing bugs would be painful.
- Study notes: this is a clean `spi-mem` implementation with strong op sanitization and careful handling of unaligned command buffers.

## `sources/bpf-next/drivers/spi/spi-img-spfi.c`
- Purpose: Imagination SPFI controller driver supporting PIO and DMA SPI transfers, including dual/quad modes.
- Important symbols/config: `struct img_spfi` stores clocks, MMIO/phys base, DMA channels, and DMA-busy flags. `img_spfi_config()` sets per-CS bit clock divisor, transfer size, DMA enable bits, and transfer mode; `img_spfi_start_pio()` polls FIFO status/data registers; `img_spfi_start_dma()` configures slave DMA against 8-bit or 32-bit FIFOs; `spfi_wait_all_done()` gates completion.
- Dependencies/integration: depends on clocks (`sys`, `spfi`), DMAEngine, runtime/system PM, optional DT property `img,supports-quad-mode`, and optional `spfi-max-frequency`.
- Risks: DMA completion callbacks call `spfi_wait_all_done()` themselves, so hardware completion semantics matter; DMA fallback is all-or-nothing at probe time; transfer size is limited by `SPFI_TRANSACTION_TSIZE_MASK`; only 8-bit and 32-bit BPW are advertised.
- Study notes: notable for separate 8-bit vs 32-bit FIFO paths and for enabling only error IRQs while polling normal FIFO progress in PIO.

## `sources/bpf-next/drivers/spi/spi-imx.c`
- Purpose: large multi-generation Freescale/NXP i.MX SPI driver covering CSPI/ECSPI variants, host/target mode, polling/PIO/DMA, dynamic burst sizing, and per-SoC register layouts.
- Important symbols/config: `struct spi_imx_devtype_data` abstracts SoC-specific operations; `struct spi_imx_data` carries live transfer state, DMA packaging, target-mode flags, and chosen tx/rx accessors. Key paths are `spi_imx_setupxfer()`, `spi_imx_transfer_one()`, `spi_imx_poll_transfer()`, `spi_imx_pio_transfer()`, and the large DMA pipeline (`spi_imx_dma_data_prepare()`, `spi_imx_dma_submit()`, `spi_imx_dma_transfer()`).
- Dependencies/integration: ties into device tree compat tables, runtime PM, pinctrl sleep/default states, SDMA, and SPI controller features like GPIO SS, `SPI_CS_WORD`, `SPI_READY`, target abort, and per-transfer word delays.
- Risks: complexity is high: endian-swapped FIFO packing, dynamic burst vs fixed word delay modes, two-package DMA splitting for >512-byte ECSPI bursts, target-mode hardware quirks, and DMA fallback paths all interact. Several behaviors are variant-specific and controlled indirectly by `devtype_data`.
- Study notes: this file is effectively a framework for i.MX SPI generations. Read via `devtype_data` first, then the common transfer engine, then the DMA helpers.

## `sources/bpf-next/drivers/spi/spi-ingenic.c`
- Purpose: Ingenic SoC SPI host driver with regmap-based MMIO, optional DMA, and SoC-specific frame-length field layouts.
- Important symbols/config: `struct jz_soc_info` defines BPW mask, frame-length field, endianness capability, max speed, and native CS count. `spi_ingenic_prepare_transfer()` programs divisor and frame length; `spi_ingenic_transfer_one()` chooses DMA vs synchronous typed PIO loops (`spi_ingenic_tx8/16/32`); `spi_ingenic_prepare_message()` encodes mode/bit order/CS polarity.
- Dependencies/integration: uses `regmap`, `regmap_field`, common SPI DMA mapping (`spi_xfer_is_dma_mapped()`), DT match data, and an internal header for shared definitions.
- Risks: DMA assumes both TX and RX channels exist and uses RX completion to finalize the transfer; `max_dma_len` is fixed to FIFO size even though `can_dma()` also consults DMA caps; CS handling waits for `END` on deassert, which can expose latency on bad hardware states.
- Study notes: compact example of using `regmap_field` to hide SoC register layout differences while keeping one driver body.

## `sources/bpf-next/drivers/spi/spi-intel-pci.c`
- Purpose: PCI transport wrapper for the Intel SPI flash core driver.
- Important symbols/config: `intel_spi_pci_set_writeable()` toggles the PCI BCR `WPD` bit to try to disable write protection; boardinfo variants (`bxt_info`, `cnl_info`) select controller family.
- Dependencies/integration: obtains MMIO BAR 0 via `pcim_iomap_region()`, duplicates `intel_spi_boardinfo`, sets `info->data = pdev`, and delegates all real logic to `intel_spi_probe()`.
- Risks: write-enable success depends on platform firmware allowing BCR writes; ID table mixes BXT/CNL families entirely through static `driver_data`.
- Study notes: thin glue layer; the only hardware-specific behavior here is the BCR write-protect override attempt.

## `sources/bpf-next/drivers/spi/spi-intel-platform.c`
- Purpose: platform-device wrapper for the same Intel SPI flash core.
- Important symbols/config: `intel_spi_platform_probe()` expects `struct intel_spi_boardinfo` in platform data and ioremaps resource 0 before calling `intel_spi_probe()`.
- Dependencies/integration: platform driver shares the `intel_spi_groups` sysfs attributes from the core and exposes alias `platform:intel-spi`.
- Risks: no fallback if platform data is absent; all family-specific behavior must be pre-populated by the parent platform code.
- Study notes: essentially transport glue; useful only in combination with `spi-intel.c` and platform data definitions from the x86 header.

## `sources/bpf-next/drivers/spi/spi-intel.c`
- Purpose: core Intel PCH/PCU SPI flash controller driver exposing SPI NOR flash chips through `spi-mem`, with both hardware and software sequencer support.
- Important symbols/config: `struct intel_spi` tracks register windows, lock/protection state, chip topology, sequencer mode, supported opcodes, and chosen mem-op table. Core helpers are `intel_spi_init()`, `intel_spi_read_desc()`, `intel_spi_fill_partition()`, and the operation executors (`intel_spi_read_reg()`, `write_reg()`, `read()`, `write()`, `erase()`) backed by `intel_spi_hw_cycle()` / `intel_spi_sw_cycle()`.
- Dependencies/integration: depends on SPI NOR opcodes, MTD partitioning, `spi-mem` dirmap support, transport wrappers (`pci`/`platform`), and x86 platform data describing the controller type and optional `set_writeable` hook.
- Risks: writable/protected/locked behavior is firmware-governed and partially user-overridable through module params; SW sequencer support is limited to BIOS-programmed opmenus when locked; operations are tightly bounded by 64-byte FIFO and 4 KiB HW-sequencer boundaries; descriptor parsing assumes Intel flash descriptor layout.
- Study notes: the central distinction is HW sequencer vs SW sequencer. The driver also synthesizes child `spi-nor` devices manually instead of waiting for external device enumeration.

## `sources/bpf-next/drivers/spi/spi-intel.h`
- Purpose: small public header for the Intel SPI core.
- Important symbols/config: exports `intel_spi_groups[]` for sysfs attribute sharing and `intel_spi_probe()` for transport wrappers; includes `linux/platform_data/x86/spi-intel.h` for `intel_spi_boardinfo`.
- Dependencies/integration: used by both PCI and platform frontends to invoke the shared probe path.
- Risks: none beyond tight coupling to the x86 platform-data contract.
- Study notes: confirms the intended split: transport-specific probe code is outside, controller logic stays in `spi-intel.c`.

## `sources/bpf-next/drivers/spi/spi-iproc-qspi.c`
- Purpose: Broadcom iProc/Northstar2 QSPI interrupt-controller wrapper around the shared Broadcom QSPI core.
- Important symbols/config: `struct bcm_iproc_intc` implements `bcm_qspi_soc_intc` callbacks over SoC-specific interrupt registers. `bcm_iproc_qspi_get_l2_int_status()` maps per-bit status registers to core `MSPI_DONE`/`BSPI_DONE`/`BSPI_ERR`; `bcm_iproc_qspi_int_ack()` and `_int_set()` ack/mask them with optional big-endian MMIO handling.
- Dependencies/integration: depends entirely on `spi-bcm-qspi.h` / `bcm_qspi_probe()` and only supplies SoC-level interrupt plumbing plus DT matches.
- Risks: interrupt mapping is indirect and depends on `get_qspi_mask(type)` semantics from the unseen shared core; only 7 interrupt slots are scanned.
- Study notes: useful to understand how Broadcom splits common QSPI engine logic from per-SoC interrupt register layout.

## `sources/bpf-next/drivers/spi/spi-jcore.c`
- Purpose: simple polling SPI controller driver for J-Core.
- Important symbols/config: `struct jcore_spi` caches CS bits, speed divisor bits, requested speed, and reference clock. `jcore_spi_wait()` busy-polls the BUSY bit, `jcore_spi_program()` writes combined CS/speed control, `jcore_spi_chipsel()` manipulates the controller’s encoded CS bits, and `jcore_spi_txrx()` performs byte-at-a-time full-duplex transfers.
- Dependencies/integration: platform driver using one MMIO region, optional `ref_clk`, and the standard SPI controller hooks `transfer_one` and `set_cs`.
- Risks: transfer path is entirely synchronous and polling; timeout is a raw loop count, not time-based; driver assumes 8-bit transfers despite not advertising a BPW mask explicitly.
- Study notes: good minimal example of a controller that encodes both chipselect and baud divider in one control register and finalizes transfers directly from `transfer_one()`.

## `sources/bpf-next/drivers/spi/spi-kspi2.c`
- Purpose: KEBA FPGA SPI host driver using an auxiliary bus device and a hardware semaphore (`IN_USE`) for multi-processor sharing.
- Important symbols/config: `struct kspi2` stores mapped registers, derived base clock, a shadowed control register, and a list of child SPI devices to auto-register. `kspi2_inuse_lock()`/`unlock()` manage the semaphore, `kspi2_calc_minimal_divider()` maps requested speed to power-of-two divisors, `kspi2_process_transfer()` does byte-wise polling I/O, and `kspi2_register_devices()` instantiates board-described children.
- Dependencies/integration: depends on `struct keba_spi_auxdev` metadata from the KEBA auxiliary framework, `spi_board_info` arrays supplied by the parent, and the SPI controller prepare/unprepare hardware hooks.
- Risks: only byte-granular transfers are supported (`bits_per_word` must be divisible by 8); chipselect count is set to 255 and child device registration is manual, so integration depends heavily on correct auxiliary metadata; semaphore waits can stall for up to 10 seconds.
- Study notes: the distinctive feature is external arbitration via the controller’s `IN_USE` bit, not Linux locking alone.
