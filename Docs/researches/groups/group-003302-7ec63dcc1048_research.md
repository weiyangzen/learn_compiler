## `sources/bpf-next/drivers/spi/spi-cadence-quadspi.c`
- Purpose: SPI-mem-capable Cadence QSPI/OSPI host driver for NOR/NAND flashes, covering STIG command mode, direct AHB/DAC reads/writes, indirect transfers, optional DMA, runtime PM, and SoC-specific quirks.
- Important symbols/configuration: `struct cqspi_st` is the central controller state; `struct cqspi_driver_platdata` carries per-compatible capabilities/quirks/callbacks; `cqspi_exec_mem_op()` is the SPI-mem entrypoint; `cqspi_mem_process()` dispatches to STIG vs direct vs indirect paths; many `CQSPI_*` quirk bits gate behavior like disabling DAC/STIG/runtime PM or enabling external DMA/device reset.
- Dependencies: Linux SPI-mem core, platform/OF, bulk clocks, reset, runtime PM, DMAengine, completion/IRQ APIs, and Xilinx ZynqMP firmware mux APIs for Versal DMA mode. Device-tree properties drive timing/FIFO/trigger-address/CS topology.
- Integration role: registers as a `platform_driver`, exposes `spi_controller_mem_ops`, builds per-flash timing data from child nodes, and maps SoC compatibles in `cqspi_dt_ids` to quirk tables and DMA helpers.
- Risks: heavy complexity around DTR/octal setup, interrupt-vs-polling races in indirect read, DMA mode toggling/reset ordering, refcount-based teardown, and many SoC-specific branches; direct-mode memory copies assume address range fits AHB window; write-completion behavior changes based on flash/controller limitations.
- Study notes: follow flow `probe -> controller_init -> spi_register_controller -> exec_mem_op`; key transfer helpers are `cqspi_command_read/write()`, `cqspi_read()/write()`, `cqspi_indirect_*_execute()`, and `cqspi_versal_indirect_read_dma()`; compatible tables at bottom are the quickest way to understand feature deltas.

## `sources/bpf-next/drivers/spi/spi-cadence-xspi.c`
- Purpose: Cadence XSPI flash controller driver centered on STIG command execution plus SDMA-assisted data phases, with a Marvell-overlay variant adding custom clock/PHY/xfer handling.
- Important symbols/configuration: `struct cdns_xspi_dev` holds mapped regions (`iobase`, `auxbase`, `sdmabase`, optional `xferbase`), completions, active CS, and function pointers for SDMA/interrupt handling; command register packing is encoded in many `CDNS_XSPI_CMD_FLD_*` macros; `cdns_xspi_send_stig_command()` is the core mem-op executor.
- Dependencies: SPI-mem core, platform resources by name or index, IRQ/completions, property/fwnode APIs, and optional Marvell-specific PHY/clock overlay registers. No generic DMAengine usage; SDMA is controller-internal.
- Integration role: provides `spi_controller_mem_ops` for normal Cadence and Marvell variants, plus `transfer_one_message` on Marvell overlay for a generic command/xfer path not limited to SPI-mem.
- Risks: command-packing logic is register-layout dense and easy to break; waits on completions are mostly unbounded except low-level polling helpers; Marvell transfer path performs bit reversal and manual qword ring tracking; PHY/DLL lock handling is minimal and failure reporting sparse.
- Study notes: separate the file mentally into three layers: generic STIG mem-op path, Marvell overlay clock/PHY setup, and Marvell `transfer_one_message_b0()` generic transfer path. `cdns_xspi_controller_init()` validates hardware via magic/version/features before registration.

## `sources/bpf-next/drivers/spi/spi-cadence.c`
- Purpose: Cadence SPI controller driver supporting both host and target mode with interrupt-driven FIFO transfers and runtime PM.
- Important symbols/configuration: `struct cdns_spi` stores register/clock/buffer state; `cdns_spi_init_hw()` resets controller state; `cdns_transfer_one()` primes FIFO and enables IRQ-driven progress; `cdns_spi_irq()` drains RX/fills TX until complete; clock mode/frequency are configured per message/transfer.
- Dependencies: platform resources, two clocks (`pclk`, `ref_clk`), optional reset control, OF properties (`spi-slave`, `num-cs`, `is-decoded-cs`), SPI core host/target APIs, and runtime PM.
- Integration role: standard SPI controller, not SPI-mem. It exposes manual chip-select handling in host mode and `target_abort` in slave mode, and adapts word width support for the `cix,sky1-spi-r1p6` compatible.
- Risks: alignment checks in `cdns_spi_reader()/writer()` only log and return, leaving transfer state partially advanced; interrupt logic depends on TX-overwater/MODF semantics; comments note hardware quirks requiring ER toggles and fixed delays.
- Study notes: the controller is fundamentally FIFO/interrupt based. Probe path differs materially between host and target. FIFO depth is discovered by writing `THLD` max and reading it back.

## `sources/bpf-next/drivers/spi/spi-cavium-octeon.c`
- Purpose: platform-driver wrapper for Cavium Octeon SPI, delegating actual transfer logic to shared Cavium code.
- Important symbols/configuration: `octeon_spi_probe()` allocates host, maps registers, fills `struct octeon_spi` register offsets/system clock, and sets controller callbacks to `octeon_spi_transfer_one_message`.
- Dependencies: platform resource mapping, OF matching, Octeon clock-rate helper `octeon_get_io_clock_rate()`, and shared definitions in `spi-cavium.h`.
- Integration role: provides SoC-specific register base/offset layout for the generic Cavium MPI transfer engine implemented in `spi-cavium.c`.
- Risks: very thin layer, so correctness depends almost entirely on shared code and hardcoded register offsets; only 8-bit words supported.
- Study notes: compare with `spi-cavium-thunderx.c` to see the common/shared split: this file is transport/bus discovery only.

## `sources/bpf-next/drivers/spi/spi-cavium-thunderx.c`
- Purpose: PCI wrapper for the same Cavium/Octeon-style SPI engine, adapted to ThunderX register offsets and PCI resource discovery.
- Important symbols/configuration: `thunderx_spi_probe()` uses managed PCI enable/region/iomap, gets a clock, programs different register offsets (`0x1000`-based), and reuses `octeon_spi_transfer_one_message`.
- Dependencies: PCI core, managed PCI helpers, optional clock, shared Cavium SPI structures/helpers from `spi-cavium.h`.
- Integration role: bridges the shared Cavium transfer implementation to ThunderX hardware packaging and address map; marks controller half-duplex.
- Risks: fallback to `SYS_FREQ_DEFAULT` if clock rate is zero may hide platform description issues; otherwise the file is mostly glue.
- Study notes: the meaningful behavioral differences from Octeon are PCI setup, offset values, and `SPI_CONTROLLER_HALF_DUPLEX`.

## `sources/bpf-next/drivers/spi/spi-cavium.c`
- Purpose: shared transfer engine for Cavium MPI-based SPI controllers used by both Octeon and ThunderX wrappers.
- Important symbols/configuration: `octeon_spi_do_transfer()` builds `cvmx_mpi_cfg` and `cvmx_mpi_tx` words from SPI mode/speed/CS, writes up to `OCTEON_SPI_MAX_BYTES` per burst, and keeps CS asserted across chunks using `leavecs`; `octeon_spi_wait_ready()` polls the busy bit.
- Dependencies: shared ABI/layout definitions in `spi-cavium.h`, 64-bit MMIO accessors (`readq/writeq`), SPI core message iteration.
- Integration role: this is the only place real transaction semantics live for Cavium drivers; wrapper drivers only supply base address, offsets, and clock frequency.
- Risks: purely polling-based with `__delay(500)` busy waits; max transfer chunk is 9 bytes, so large messages loop frequently; no interrupt/DMA path; CS handling depends on hardware `leavecs` behavior.
- Study notes: watch `p->last_cfg` caching and `p->cs_enax` accumulation; the code writes each byte to separate 64-bit data slots before arming a transaction.

## `sources/bpf-next/drivers/spi/spi-cavium.h`
- Purpose: shared Cavium SPI ABI/header defining controller state, register-offset helpers, hardware limits, and MPI register union layouts.
- Important symbols/configuration: `struct octeon_spi`, `struct octeon_spi_regs`, constants `OCTEON_SPI_MAX_BYTES`/`OCTEON_SPI_MAX_CLOCK_HZ`, offset macros `OCTEON_SPI_CFG/STS/TX/DAT0`, and large `union cvmx_mpi_*` bitfield descriptions for multiple Octeon generations.
- Dependencies: Linux clock/SPI types and architecture-specific endian bitfield layout assumptions.
- Integration role: provides the binary register contract used directly by `spi-cavium.c` and the two frontend drivers.
- Risks: bitfield unions are architecture/compiler-layout sensitive by nature; many SoC variant structs share names/fields but differ subtly.
- Study notes: this file is effectively the hardware programming manual encoded in C. Understanding `cvmx_mpi_cfg` and `cvmx_mpi_tx` explains nearly all of `spi-cavium.c`.

## `sources/bpf-next/drivers/spi/spi-ch341.c`
- Purpose: USB-to-SPI host driver for the CH341A adapter using vendor bulk commands to emulate SPI transfers and CS control.
- Important symbols/configuration: `struct ch341_spi_dev` stores USB pipes, URB, and small fixed TX/RX buffers; `ch341_set_cs()` sends `UIO_STREAM` commands; `ch341_transfer_one()` sends one `SPI_STREAM` packet and immediately reads the reply; fixed packet size is `CH341_PACKET_LENGTH` (32 bytes).
- Dependencies: USB core bulk messaging/URBs and SPI core host APIs. The driver also auto-creates a child device via static `spi_board_info chip`.
- Integration role: registers a SPI controller on USB probe and then instantiates a fixed `"spi-ch341a"` device on that bus.
- Risks: transfer helper assumes `trans->tx_buf` is valid and copies from it unconditionally; `len` is capped to 32 bytes so larger transfers are truncated rather than segmented; background RX URB is submitted but not integrated into transfer completion.
- Study notes: this is a minimal adapter driver rather than a robust SPI engine. The static child creation and single-packet transfer path are the main behavioral constraints.

## `sources/bpf-next/drivers/spi/spi-clps711x.c`
- Purpose: simple interrupt-driven SPI bus driver for CLPS711X/EP7209 using a single SYNCIO register path and syscon-backed clock phase control.
- Important symbols/configuration: `struct spi_clps711x_data` holds SYNCIO MMIO, syscon, clock, and active transfer pointers; `spi_clps711x_prepare_message()` toggles `SYSCON3_ADCCKNSEN` based on `SPI_CPHA`; `spi_clps711x_transfer_one()` starts transfer by writing first byte plus frame-length bits; ISR shifts one byte per interrupt until completion.
- Dependencies: clock API, regmap/syscon, platform IRQ/resource mapping, SPI core.
- Integration role: very small host driver using GPIO descriptors for CS and relying on one-byte interrupt cadence.
- Risks: no explicit handling for modes beyond CPHA/CS_HIGH; per-transfer clock rate is set directly with no error check; transfer width is limited to 1..8 bits.
- Study notes: flow is straightforward: start first byte in `transfer_one()`, continue byte-by-byte in ISR, finalize on `len == 0`.

## `sources/bpf-next/drivers/spi/spi-coldfire-qspi.c`
- Purpose: ColdFire queued-SPI host driver with external chip-select control callbacks, 8/16-bit queued transfers, interrupt wakeups, and runtime/system PM.
- Important symbols/configuration: `struct mcfqspi` contains MMIO, IRQ, clock, and board-provided `mcfqspi_cs_control`; `mcfqspi_transfer_msg8()` and `_msg16()` implement the queue-buffer programming model; `mcfqspi_transfer_one()` sets `QMR` based on mode/speed and dispatches by word size.
- Dependencies: platform data is mandatory (`mcfqspi_platform_data` and CS-control ops), MMIO/IRQ/clock APIs, runtime PM.
- Integration role: standard SPI controller with custom board-owned CS sequencing rather than generic GPIO/native CS logic.
- Risks: probe hard-depends on platform data, so no DT-native configuration here; transfer code uses wait queues on hardware-cleared `SPE` with no explicit timeout; 16-bit path assumes even transfer lengths.
- Study notes: the queued hardware model matters: command RAM, TX RAM, RX RAM, and queue wrap (`QWR`) are manually staged in chunks of 8/16 entries.

## `sources/bpf-next/drivers/spi/spi-cs42l43.c`
- Purpose: SPI controller driver embedded inside the Cirrus CS42L43 MFD, plus optional creation of downstream amplifier SPI devices through firmware/software-node plumbing.
- Important symbols/configuration: `struct cs42l43_spi` ties the SPI controller to the parent `regmap`; `cs42l43_transfer_one()` sets a clock divisor, configures read/write length registers, starts the transfer, then moves data through 16-byte FIFOs via `cs42l43_spi_tx()`/`_rx()`; `cs42l43_spi_probe()` also synthesizes sidecar `cs35l56` devices when firmware reports them.
- Dependencies: parent CS42L43 MFD/regmap, runtime PM, GPIO/ACPI/OF/fwnode/software-node APIs, SPI core.
- Integration role: this is both a controller driver and a bridge/orchestrator for attached smart amplifiers, especially in ACPI sidecar configurations.
- Risks: transfer path is half-duplex only and picks either TX or RX branch; no mixed full-duplex support; board/device creation logic is firmware-shape dependent and fairly intricate; comments note CS workaround by selecting a nonexistent internal CS when using GPIO CS.
- Study notes: split understanding into controller mechanics vs enumeration mechanics. The sidecar path (`nsidecars`) is as important as the SPI engine itself.

## `sources/bpf-next/drivers/spi/spi-davinci.c`
- Purpose: TI DaVinci/DA8xx/Keystone SPI master driver built on `spi_bitbang`, supporting polled, interrupt, and DMA transfer modes with per-device configuration.
- Important symbols/configuration: `struct davinci_spi_platform_data` describes IP variant/prescaler/quirks; `struct davinci_spi_config` is per-slave timing/parity/IO-mode config; `davinci_spi_setup_transfer()` programs `SPIFMT0` and optionally `SPIDELAY`; `davinci_spi_bufs()` is the central transfer routine switching between PIO/IRQ/DMA; OF parsing fills only a subset of pdata.
- Dependencies: platform resources, clock, DMAengine, GPIO descriptors, `spi_bitbang`, OF match data, optional board `controller_data`.
- Integration role: older-style SPI master with rich per-chip timing controls and optional DMA, exporting generic SPI message semantics rather than SPI-mem ops.
- Risks: uses only `SPIFMT0` regardless of chip select, so per-CS config is serialized in software; DMA RX-only workaround mutates `tx_sg`; timeout/error handling depends on flag polling; some DT comments admit incomplete binding coverage.
- Study notes: key branch is `davinci_spi_can_dma()` plus `spicfg->io_type`. This file mixes legacy board-data assumptions with partial DT support.

## `sources/bpf-next/drivers/spi/spi-dln2.c`
- Purpose: host driver for the Diolan DLN-2 USB/MFD SPI adapter, translating SPI operations into DLN2 firmware commands.
- Important symbols/configuration: `struct dln2_spi` caches port, speed, bpw, mode, CS, and owns a reusable command buffer; many `DLN2_SPI_*` command constants map the firmware protocol; `dln2_spi_transfer_setup()` lazily reconfigures speed/mode/bpw by disabling the module first; `dln2_spi_rdwr()` segments transfers into chunks of `DLN2_SPI_MAX_XFER_SIZE` while preserving CS via `DLN2_SPI_ATTR_LEAVE_SS_LOW`.
- Dependencies: DLN2 MFD transport helpers (`dln2_transfer*`), platform data with DLN2 port number, runtime PM, SPI core.
- Integration role: controller front-end over another subsystem’s command mailbox, not direct hardware MMIO.
- Risks: every reconfiguration requires module disable/enable, so transfer latency may be high; endian-conversion helpers are correctness-critical for BE; runtime/suspend resets cached state and assumes re-setup on next transfer.
- Study notes: understand the protocol layers in order: module enable, CS enable/select, bus parameter setup, then segmented read/write/read-write commands. This file is protocol-heavy rather than timing/IRQ-heavy.

## `sources/bpf-next/drivers/spi/spi-dw-core.c`
- Purpose: generic Synopsys DesignWare SPI controller core used by platform-specific glue drivers, covering host/target mode, IRQ/poll/DMA transfers, debugfs, and optional SPI-mem support.
- Important symbols/configuration: `dw_spi_set_cs()` handles native CS semantics; `dw_writer()`/`dw_reader()` move FIFO data; `dw_spi_transfer_one()` selects DMA vs IRQ vs polling; `dw_spi_update_config()` programs `CTRLR0/1`, clock divider, and RX sample delay; `dw_spi_exec_mem_op()` provides a special native-CS-safe SPI-mem implementation; `dw_spi_add_controller()`/`remove_controller()` are the public lifecycle APIs.
- Dependencies: internal helpers from `internals.h` and `spi-dw.h`, optional DMA ops supplied by glue, SPI/SPI-mem core, OF/property APIs, debugfs.
- Integration role: reusable controller core. Glue drivers populate `struct dw_spi` fields such as register base, IRQ, max clock, DMA ops, caps, and optional custom mem/set_cs behavior, then call `dw_spi_add_controller()`.
- Risks: SPI-mem path disables local IRQs/preemption to keep native CS asserted and avoid RX overflow, which is effective but sensitive to platform latency and max bus frequency; several behaviors depend on IP generation/cap bits; mixed DMA/PIO state uses shared fields and careful reset is required on errors.
- Study notes: the file’s main abstractions are hardware capability detection (`dw_spi_hw_init()`), generic transfer machinery, and the special-case memory-op path. For research, trace `dw_spi_add_controller()` first, then `dw_spi_transfer_one()`, then the SPI-mem helpers.
