## `sources/bpf-next/drivers/ata/pata_hpt37x.c`
HighPoint HPT370/370A/372/302/371/372A/374 libata PCI driver for PATA/UDMA66-133 controllers. It is table-driven around `struct hpt_clock` timing words and `struct hpt_chip` clock capabilities, then selects a chipset-specific `ata_port_operations` profile and `ata_port_info` during `hpt37x_init_one()`.

- Important symbols: `hpt37x_timings_{33,50,66}` encode PCI config timing words; `hpt37x_find_mode()` resolves mode-to-register data from `host->private_data`; `hpt370_filter`, `hpt370a_filter`, `hpt372_filter` blacklist unsafe DMA/UDMA modes for specific drives or SATA bridges; `hpt37x_pre_reset()` resets channel state machines and disables “fast interrupt prediction”.
- Clocking/config: `hpt37x_pci_clock()` measures PCI clock from BAR4/0x90 or a BIOS fallback path; `hpt37x_clock_slot()` maps frequency bands to timing tables; `hpt37x_calibrate_dpll()` plus `0x5b/0x5c` config writes switch some parts to DPLL-based 50/66 MHz timings when native clock tables are missing or unsuitable.
- DMA/cable handling: older HPT370 uses `hpt370_bmdma_stop()` with aggressive engine reset, later chips use `hpt37x_bmdma_stop()` and BW status checks; HPT374 function 1 uses `hpt374_fn1_cable_detect()` because cable-sense routing differs.
- Integration role: PCI probe chooses subtype by device ID plus revision, programs generic PCI latency/cache settings, optionally disables ghost channels on HPT371, then delegates to `ata_pci_bmdma_init_one()` with selected timings in `private_data`.
- Risks/study notes: timing selection is entirely magic-value driven; subtype detection is revision-sensitive; there are explicit `BUG()` paths if a transfer mode is missing from the timing table; DPLL stabilization failure hard-aborts probe.

## `sources/bpf-next/drivers/ata/pata_hpt3x2n.c`
Driver for newer HighPoint 371N/372N/302N controllers, structurally similar to `pata_hpt37x` but centered on a fixed 66 MHz DPLL timing table and runtime clock-source switching between PCI and PLL.

- Important symbols: `hpt3x2n_clocks[]` includes UDMA7..PIO0 timings; `hpt3x2n_set_mode()` writes timing subsets into per-device PCI config registers; `hpt372n_filter()` blocks lower UDMA and MWDMA for Marvell-bridged SATA devices.
- Clock control: `hpt3x2n_set_clock()` manipulates BAR4 MMIO registers (`0x70`..`0x7b`) to tristate buses, switch source (`0x21` PLL or `0x23` PCI), and reset channels; `hpt3x2n_use_dpll()` requires DPLL for writes and 66 MHz PCI; `hpt3x2n_qc_defer()` serializes cross-port access when a clock-source flip would conflict with an active peer port.
- Probe/init: `hpt3x2n_init_one()` identifies N-series devices via revision gates, calibrates DPLL through `0x5b/0x5c`, sets `host->private_data` to bitflags (`PCI66`, `USE_DPLL`), and hands off to `ata_pci_bmdma_init_one()`.
- Integration role: custom `qc_issue`/`qc_defer` is the main architectural difference versus simpler libata PCI drivers; transfer scheduling depends on controller-global clock state, not only per-port state.
- Risks/study notes: `private_data` is used as an integer flag container cast through `void *`; timing table is hard-coded to 66 MHz DPLL; comments note PLL policy is unfinished.

## `sources/bpf-next/drivers/ata/pata_hpt3x3.c`
Driver for HPT343/363-era controllers with simple PCI-config timing programming and optional DMA support compiled under `CONFIG_PATA_HPT3X3_DMA`.

- Important symbols: `hpt3x3_set_piomode()` and `hpt3x3_set_dmamode()` write mode numbers into config dwords `0x44` and `0x48`; timing model is simple mode-index encoding rather than large lookup tables.
- DMA path: conditional helpers `hpt3x3_freeze()`, `hpt3x3_bmdma_setup()`, and `hpt3x3_atapi_dma()` implement workarounds for hangs, stale DMA status bits, and outright reject ATAPI DMA.
- Probe/init: `hpt3x3_init_chipset()` resets register `0x80` and varies PCI latency depending on `PCI_COMMAND_MEMORY`; `hpt3x3_init_one()` maps only BAR4, derives taskfile/ctl offsets from that single region, and activates via `ata_bmdma_interrupt`.
- Integration role: uses hand-built `ata_host_alloc_pinfo()`/`pcim_iomap_regions()` plumbing instead of `ata_pci_bmdma_init_one()` because all taskfile access is forced through BAR4 to dodge hardware errata.
- Risks/study notes: DMA support is build-time optional and marked “Further debug needed”; `probe` does chipset setup before `pcim_enable_device()`, which is unusual but consistent with legacy assumptions in this file.

## `sources/bpf-next/drivers/ata/pata_icside.c`
ARM/Acorn expansion-card PATA driver for ICS IDE hardware, supporting distinct “v5” and “v6” PCB layouts plus custom DMA through the RiscPC IOMD DMA engine rather than PCI-style BMDMA.

- Important symbols: `struct pata_icside_state` tracks IRQ ports, IOC base, controller type, DMA channel, per-port routing and cached DMA cycle speeds; `struct pata_icside_info` is a probe-time assembly object describing mapped resources and port layouts.
- IRQ/config variants: `pata_icside_ops_arcin_v5` and `_v6` implement board-specific interrupt enable/disable/pending operations; `pata_icside_register_v5()`/`_v6()` map different resources and populate per-port `portinfo`.
- DMA path: `pata_icside_set_dmamode()` converts ATA timing requirements into one of four IOMD DMA timing types A-D; `pata_icside_bmdma_setup/start/stop/status()` adapt libata BMDMA hooks to the shared IOMD DMA channel and board-specific interrupt status bits.
- Integration role: expansion-card probe reads four ID bits from `ICS_IDENT_OFFSET`, selects board generation, optionally enables EASI access, then allocates a simplex `ata_host` and per-port register windows with `pata_icside_setup_ioaddr()`.
- Risks/study notes: driver relies on shared IRQ/simplex assumptions rather than enforcing mutual exclusion itself; `postreset` can permanently mark empty ports disabled to suppress floating-interrupt noise on v6 boards.

## `sources/bpf-next/drivers/ata/pata_imx.c`
Freescale i.MX PATA platform driver for a single PIO-only libata port. It programs controller-specific timing bytes based on the SoC clock rate and ATA timing calculations.

- Important symbols: `struct pata_imx_priv` holds the enabled clock, MMIO base, and saved control register for suspend/resume; `pata_imx_set_timing()` computes byte register values for `PATA_IMX_ATA_TIME_*`.
- Timing/config: `pata_imx_set_piomode()` updates timing registers then toggles `PATA_IMX_ATA_CTRL_IORDY_EN` depending on `ata_pio_need_iordy()`. Static arrays `pio_t4`, `pio_t9`, `pio_tA` supply extra per-mode delays.
- Probe/init: `pata_imx_probe()` gets the IRQ, enables the functional clock, maps one MMIO resource, derives taskfile addresses from fixed offsets `PATA_IMX_DRIVE_DATA`/`CONTROL`, deasserts FIFO/ATA resets, enables interrupts, then activates with `ata_sff_interrupt`.
- Integration role: pure platform/of driver with `compatible = "fsl,imx27-pata"` and standard PM ops that save/restore controller state around clock gating.
- Risks/study notes: TODO explicitly says DMAengine support is missing; timing writes use `writeb`/`__raw_writel` without extra ordering commentary; only PIO4 is exposed.

## `sources/bpf-next/drivers/ata/pata_isapnp.c`
Minimal ISA PnP PATA driver that exposes one legacy PIO-only ATA port from `PNP0600` devices.

- Important symbols: two port-op sets differ only in whether `lost_interrupt` polling is allowed; `isapnp_noalt_port_ops` disables that fallback when no alternate-status port exists.
- Probe/init: `isapnp_init_one()` validates PnP port resources, optionally wires an IRQ/interrupt handler, maps cmd and optional ctl ports with `devm_ioport_map()`, sets `ATA_PIO0`, and activates with either `ata_sff_interrupt` or no IRQ handler.
- Integration role: pure legacy glue from ISA PnP enumeration into libata SFF core; no custom timing, DMA, or reset logic.
- Risks/study notes: assumes non-shared IRQ and PIO-only hardware; the driver description explicitly frames it as basic legacy compatibility, not performance tuning.

## `sources/bpf-next/drivers/ata/pata_it8213.c`
Single-port PCI driver for the ITE IT8213, described as ICH/PIIX-like for timing layout but with different cable detection and no secondary channel.

- Important symbols: `it8213_pre_reset()` uses PCI enable bit `0x41:0x80`; `it8213_cable_detect()` interprets config byte `0x42` bit 1 with a note that early docs were wrong.
- Timing/config: `it8213_set_piomode()` and `it8213_set_dmamode()` mimic PIIX-style timing programming through registers `0x40/0x42/0x44/0x48/0x4a/0x54`, including UDMA clock selection and MWDMA-via-PIO timing fallback.
- Integration role: `it8213_init_one()` supplies one real `ata_port_info` plus `ata_dummy_port_info` for the nonexistent second channel, then uses `ata_pci_bmdma_init_one()`.
- Risks/study notes: MWDMA timing path depends on required matching PIO mode and can force DMA-only behavior if drive PIO capability is lower; comments emphasize reverse semantics vs ICH/PIIX for some control bits.

## `sources/bpf-next/drivers/ata/pata_it821x.c`
Substantial driver for ITE IT8211/IT8212 and RDC D1010, handling both normal passthrough IDE mode and controller-managed “smart” RAID mode with firmware-visible quirks.

- Important symbols: `struct it821x_dev` caches clock mode, per-device desired clock priority, and timing words; `it821x_port_start()` allocates this state, detects smart mode from config byte `0x50`, and probes firmware info via custom command `0xFA`.
- Passthrough path: `it821x_passthru_set_piomode()` and `_set_dmamode()` populate cached timing words; `it821x_clock_strategy()` flips per-channel 50/66 MHz source based on device needs; `bmdma_start/stop` temporarily swap PIO/MWDMA timings because registers are shared.
- Smart mode path: `it821x_smart_qc_issue()` whitelists a small command subset; `it821x_smart_set_mode()` refuses normal tuning and trusts firmware-selected DMA/PIO; `it821x_dev_config()` and `it821x_read_id()` patch identify data, cap `max_sectors` at 255, and mark firmware-managed quirks.
- Integration role: `it821x_init_one()` chooses passthrough, smart, or RDC-specific ops; module parameter `noraid` can force IT8212 into bypass mode by rewriting several PCI config registers in `it821x_disable_raid()`.
- Risks/study notes: this file mixes real ATA devices and pseudo-RAID volumes; identify data is intentionally modified; timing is revision-sensitive (`timing10` erratum); ATAPI DMA is broadly restricted.

## `sources/bpf-next/drivers/ata/pata_ixp4xx_cf.c`
Platform/libata driver for CompactFlash on Intel IXP4xx expansion bus in TrueIDE mode. It dynamically reprograms chipselect timing and bus width between 8-bit register accesses and 16-bit data transfers.

- Important symbols: `struct ixp4xx_pata` stores the host, syscon `regmap`, chipselect timing register index, and separate cmd/ctl mappings; timing constants encode expansion-bus waveforms for PIO0-4 in 8-bit and 16-bit modes.
- Data path: `ixp4xx_set_piomode()` always configures 8-bit timing for register access; `ixp4xx_mmio_data_xfer()` takes the port lock, flips to 16-bit mode for payload transfers, handles odd trailing bytes manually, then restores 8-bit mode.
- Probe/init: `ixp4xx_pata_probe()` derives chipselect index from DT `reg`, gets parent syscon regmap, maps cmd and ctl resources separately, forces IRQ rising-edge type, and customizes libata port wiring with endian-dependent address swizzling in `ixp4xx_setup_port()`.
- Integration role: DT-driven single-port PIO-only storage driver with `compatible = "intel,ixp4xx-compact-flash"`.
- Risks/study notes: ATAPI is disabled via `ATA_FLAG_NO_ATAPI`; the driver assumes expansion-bus retiming is cheap and safe on each transfer; little-endian address swizzling is subtle and easy to misread.

## `sources/bpf-next/drivers/ata/pata_jmicron.c`
Very small PCI driver for JMicron controllers in non-AHCI IDE mode, mainly concerned with mapping logical libata ports onto firmware-configured physical PATA/SATA resources.

- Important symbols: `jmicron_pre_reset()` reads config dwords `0x40` and `0x80` to determine whether each libata port corresponds to PATA0, PATA1, or a SATA mapping, whether channels are swapped, and what cable type to report.
- Integration role: beyond custom `prereset`, it uses stock `ata_bmdma_port_ops` and `ata_pci_bmdma_init_one()` with a generic PIO4/MWDMA2/UDMA5 capability set.
- Device matching: matches any JMicron PCI IDE-class device, not specific device IDs.
- Risks/study notes: behavior depends heavily on BIOS/firmware mapping decisions; the file explicitly says it assumes that policy has already been decided outside the driver.

## `sources/bpf-next/drivers/ata/pata_legacy.c`
Generic legacy ISA-side ATA driver for fixed I/O port ranges on PC-class systems, with optional probing of primary/secondary and tertiary+ legacy IDE ports.

- Important symbols: module params `all`, `probe_all`, `probe_mask`, `autospeed`, `pio_mask`, `iordy_mask` steer scanning and “snooping” controller behavior; `legacy_probe_add()` builds a stable probe list in canonical port order.
- Controller model: `legacy_controller` entries currently distinguish BIOS-configured controllers versus “Snooping” hardware that auto-detects speed changes; `legacy_set_mode()` intentionally leaves whatever PIO mode firmware selected.
- Probe/init: `legacy_init()` scans PCI devices to avoid collisions with native IDE resources and special bridge cases (`CS5510/5520`, `MPIIX`), then instantiates `platform_device`s for requested ISA ports and activates libata hosts on fixed legacy IRQs.
- Integration role: bridges ancient non-enumerable ATA ports into libata without any PCI driver dependency; uses async synchronization to let detection settle before deciding whether to keep the host.
- Risks/study notes: deliberately conservative and PIO-only; shared global arrays `probe_list`, `legacy_data`, `legacy_host` retain state across module lifetime; tertiary probing is intentionally disabled when PCI exists unless requested.

## `sources/bpf-next/drivers/ata/pata_macio.c`
Large libata driver for Apple MacIO/PowerMac PATA controllers across multiple ASIC generations, including DBDMA support, device-tree/PPCI discovery, media-bay hotplug hooks, and per-generation timing tables.

- Important symbols: `struct pata_macio_priv` captures controller kind, OF node, optional PCI backing device, DBDMA command table, timing caches, mapped taskfile/FCR registers, and host pointer; `pata_macio_timing` tables define precomputed PIO/MWDMA/UDMA register values for each controller family.
- Timing/config: `pata_macio_invariants()` classifies controller generation from OF compatibles; `pata_macio_set_timings()` combines a device’s PIO and DMA modes into two cached timing registers; `pata_macio_apply_timings()` writes either classic or Kauai-style timing MMIO registers.
- DMA path: `pata_macio_qc_prep()` builds Apple DBDMA command chains with 64K-safe splitting; `bmdma_setup/start/stop/status` drive the DBDMA engine and handle controller-specific quirks such as KeyLargo UDMA read timing adjustment and FIFO flush behavior.
- Integration role: supports both MacIO and PCI-attached Apple ATA cells, suspend/resume, media-bay events, and custom `sdev_configure()` alignment restrictions for OHare/K2/Shasta quirks.
- Risks/study notes: this is the most architecture-specific file in the set; correctness depends on device-tree properties like `cable-type` and `AAPL,bus-id`; DBDMA table sizing is page-size-sensitive; hotplug/media-bay logic adds concurrency complexity.

## `sources/bpf-next/drivers/ata/pata_marvell.c`
Legacy-mode Marvell PATA driver for chips that also expose SATA/AHCI behavior, with minimal custom logic to determine whether the legacy PATA function is active.

- Important symbols: `marvell_pata_active()` checks BAR5 register `0x0C` on device `0x6145` to see if the PATA port is enabled; `marvell_pre_reset()` suppresses probing when that port is inactive.
- Cable handling: `marvell_cable_detect()` treats port 0 as PATA via BMDMA status bit 0 and port 1 as a SATA-mapped logical port.
- Integration role: `marvell_init_one()` publishes two `ata_port_info` variants, one capped at UDMA5 for PATA and one at UDMA6 for the SATA-mapped port; if AHCI is built and PATA is inactive, probe defers to the AHCI driver.
- Risks/study notes: non-6145 devices default to “active” because detection is unknown; the comments admit this legacy mode does not fully use hardware capability.

## `sources/bpf-next/drivers/ata/pata_mpc52xx.c`
Freescale MPC52xx on-chip ATA driver using platform resources, custom timing computation, and BestComm DMA instead of PCI BMDMA.

- Important symbols: `struct mpc52xx_ata_priv` stores IPB bus period, MMIO register block, per-device computed timings, selected device cache, and BestComm DMA state; `struct mpc52xx_ata` models the full host/FIFO/taskfile register map.
- Timing/config: `mpc52xx_ata_compute_pio_timings()`, `_compute_mdma_timings()`, and `_compute_udma_timings()` translate ATA specs into controller register fields using either 66 MHz or 132 MHz timing tables selected from IPB frequency; `mpc52xx_ata_apply_timings()` pushes per-device register sets.
- DMA path: `mpc52xx_ata_build_dmatable()` emits BestComm buffer descriptors from the scatterlist, splitting segments at `MAX_DMA_BUFFER_SIZE`; `bmdma_setup/start/stop/status` actually drive controller DMA mode bits and the external BestComm task.
- Integration role: OF probe reads optional `mwdma-mode` and `udma-mode` properties to advertise only board-supported DMA modes, initializes hardware with `mpc52xx_ata_hw_init()`, then exposes a standard libata host.
- Risks/study notes: board DT is authoritative for DMA enablement because routing and silicon errata vary; `mpc52xx_ata_compute_udma_timings()` only accepts speeds 0..2 despite timing tables having more entries, so exposed UDMA is intentionally limited.

## `sources/bpf-next/drivers/ata/pata_mpiix.c`
Driver for Intel MPIIX, a bridge-era controller whose ATA timing is PCI-configured but whose IDE ports live at legacy ISA addresses rather than PCI BARs.

- Important symbols: `IDETIM` register bits (`IORDY`, `PPE`, `FTIM`, `ENABLED`, `SECONDARY`) control both channel enable and current timing bank; `mpiix_set_piomode()` writes PIO timing plus flags into `0x6C`.
- Runtime model: because only one device timing can be active at a time, `mpiix_qc_issue()` lazily reprograms timings for the device about to receive a command and stores the currently loaded device pointer in `ap->private_data`.
- Probe/init: `mpiix_init_one()` checks `ENABLED`, chooses primary or secondary legacy port/IRQ from `SECONDARY`, maps fixed I/O ports, and activates a PIO-only libata host.
- Integration role: custom probe avoids generic PCI IDE setup because disabling the bridge would affect unrelated functions and the device does not present conventional IDE BARs.
- Risks/study notes: this is timing-bank switching hardware, not independent per-device timings; ThinkPad/PCMCIA caveat in the header notes cases where the secondary address is decoded elsewhere and must not be claimed here.

## `sources/bpf-next/drivers/ata/pata_netcell.c`
Tiny driver for Netcell “Revolution” PATA RAID hardware that mostly trusts onboard firmware but patches identify-data validity bits.

- Important symbols: `netcell_read_id()` wraps `ata_do_dev_read_id()` and forces word 85-87 validity by setting `ATA_ID_CSF_DEFAULT` bit `0x4000`.
- Integration role: generic `ata_bmdma_port_ops`, forced `ata_cable_80wire`, `ata_pci_bmdma_clear_simplex()`, then normal `ata_pci_bmdma_init_one()`.
- Capability config: exposes PIO4/MWDMA2/UDMA5 even though comments say firmware handles the real tuning.
- Risks/study notes: the only controller-specific correctness logic is identify-data repair; everything else assumes firmware is sane.

## `sources/bpf-next/drivers/ata/pata_ninja32.c`
Driver for Ninja32 CardBus PATA hardware with a custom BAR0 layout and very limited timing control.

- Important symbols: `ninja32_set_piomode()` writes one byte to `bmdma_addr + 0x1f`; `ninja32_dev_select()` forces a safe timing before device select, then restores the chosen device’s PIO timing.
- Probe/init: `ninja32_init_one()` maps BAR0, wires taskfile/ctl/BMDMA windows from fixed offsets, marks `ATA_PFLAG_PIO32|PIO32CHANGE`, programs chipset defaults with `ninja32_program()`, and activates with standard BMDMA IRQ handling.
- Integration role: despite using `ata_bmdma_port_ops`, the file explicitly treats the controller as non-generic SFF with vendor-specific register layout.
- Risks/study notes: comments note shared PIO/DMA timings but the file only implements PIO programming; various programmed register values are tagged “Unknown”, so knowledge is partly empirical.

## `sources/bpf-next/drivers/ata/pata_ns87410.c`
PIO-only PCI driver for National Semiconductor 87410, with per-channel timing programming and lazy reload on command issue.

- Important symbols: `ns87410_pre_reset()` gates ports using config bytes `0x43` and `0x47`; `ns87410_set_piomode()` computes timing via `ata_timing_compute()` and encodes setup/recovery/active into per-channel register `0x40 + 4*port`.
- Runtime model: like MPIIX, current channel timing is tracked in `ap->private_data`; `ns87410_qc_issue()` reloads if the next command targets a different device.
- Integration role: uses `ata_pci_sff_init_one()` with `ATA_PIO3` capability, custom `qc_issue`, and no DMA hooks.
- Risks/study notes: timing arrays `activebits` and `recoverbits` are controller-specific compressions rather than direct cycles; only data-port timing is said to be affected.

## `sources/bpf-next/drivers/ata/pata_ns87415.c`
Driver for NS87415 and PARISC SuperIO 87560, exposing MWDMA-only behavior with manual PIO/DMA timing flips and several errata workarounds.

- Important symbols: `ns87415_set_mode()` computes a paired read/write timing byte in registers `0x44 + 2*unit`, then toggles an IORDY/DMA enable bit in config `0x42`; `ns87415_bmdma_setup()` works around a chip bug by stuffing interrupt/error bits into the DMA command write.
- DMA path: `ns87415_bmdma_start()` switches controller timing into DMA mode immediately before starting transfer; `ns87415_bmdma_stop()` restores PIO timing afterward; `ns87415_irq_clear()` clears buggy status bits through command-register writes.
- SuperIO support: under `CONFIG_SUPERIO`, `ns87560_*` wrappers retry buggy MMIO reads and override status/taskfile/BMDMA status hooks specifically for PA-RISC’s 87560 variant.
- Integration role: `ns87415_fixup()` seeds 512-byte sector and 8-bit timing registers, and probe chooses standard or SuperIO ops before `ata_pci_bmdma_init_one()`.
- Risks/study notes: ATAPI DMA is entirely disabled; comments mention more TODO work around lazy switching and 8-bit shared timing; controller behavior depends on firmware having left it in a valid mode.
