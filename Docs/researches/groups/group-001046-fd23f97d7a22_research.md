## `sources/bpf-next/drivers/ata/pata_acpi.c`
- Purpose/integration: PCI libata PATA driver that delegates transfer-mode discovery and timing programming to ACPI `_GTM/_STM`; it registers a generic IDE-class `pci_driver` and hands most I/O to `ata_pci_bmdma_init_one()`.
- Key symbols/config: `struct pata_acpi { gtm, last, mask[2] }` caches ACPI timing state and per-device mode masks; `pacpi_pre_reset()` requires an ACPI handle and seeds `gtm`; `pacpi_discover_modes()` probes ACPI-reported transfer masks; `pacpi_qc_issue()` lazily reprograms timings on device switches when `gtm.flags` says timings are shared.
- Risks/study notes: behavior depends heavily on firmware correctness; `pacpi_port_start()` probes both `ap->link.device[]` entries before normal attach completion; cable detection is inferred from ACPI masks rather than hardware sensing.

## `sources/bpf-next/drivers/ata/pata_ali.c`
- Purpose/integration: Revision-aware libata PCI driver for ALi/ULi M5228/M5229 PATA controllers, selecting different `ata_port_operations` and masks based on chipset revision and ISA bridge state.
- Key symbols/config: global `ali_isa_bridge` feeds chipset fixups and post-reset tri-state handling; `ali_atapi_dma` module parameter defaults to off; helpers like `ali_program_modes()`, `ali_fifo_control()`, `ali_set_piomode()/set_dmamode()` write PCI config timing registers, while DMI/subsystem overrides force short-40-wire cable treatment.
- Risks/study notes: many revision branches and magic config offsets make resume/init symmetry important; ATAPI DMA is intentionally suppressed for reliability; older revisions clamp sectors to 255 and may need paired-northbridge logic to unlock UDMA.

## `sources/bpf-next/drivers/ata/pata_amd.c`
- Purpose/integration: Shared AMD/NVIDIA PCI PATA driver using libata BMDMA paths, with chipset-specific port op tables for AMD33/66/100/133 and NVIDIA variants.
- Key symbols/config: `timing_setup()` is the central timing encoder for both vendors; `nv_mode_filter()` combines cached BIOS UDMA bits from `host->private_data` with ACPI GTM limits; `amd_fifo_setup()` disables write posting for ATAPI and certain broken chips; init picks one of 10 `ata_port_info` profiles from PCI IDs and revision quirks.
- Risks/study notes: NVIDIA cable detection is explicitly distrusted, so transfer limits depend on saved firmware state and ACPI; AMD FIFO/simplex clearing differs by vendor/device; resume must restore FIFO/simplex state but does not recompute cached NVIDIA UDMA bits.

## `sources/bpf-next/drivers/ata/pata_arasan_cf.c`
- Purpose/integration: Platform libata driver for the Arasan CompactFlash controller in True IDE mode only, with custom interrupt handling and an external DMA-engine based data path layered over ATA taskfile operations.
- Key symbols/config: `struct arasan_cf_dev` holds MMIO base, completions, workqueues, DMA channel state, and current `qc`; `cf_init()/cf_exit()` manage clock, mode, and shared global IRQ enables; `data_xfer()/sg_xfer()/dma_xfer()` pump FIFO chunks via DMAengine; quirks come from `struct arasan_cf_pdata` and can disable PIO/MWDMA/UDMA capabilities.
- Risks/study notes: DMA completion is split across controller IRQs, workqueues, and delayed polling of ATA BUSY/DRQ, so ordering bugs are plausible; the probe falls back to PIO-only when IRQ setup fails; controller IRQ registers are shared with XD hardware, so mask handling is critical.

## `sources/bpf-next/drivers/ata/pata_artop.c`
- Purpose/integration: PCI libata driver for ARTOP 62xx/628x controllers, using distinct timing layouts for 6210 vs 6260-style chips and standard BMDMA activation.
- Key symbols/config: `clock` is a static software knob choosing normal vs “overclocked” timing tables; `artop6210_*` and `artop6260_*` helpers program different PCI timing registers; `artop6210_qc_defer()` serializes commands across both channels on 6210 hardware; `atp8xx_fixup()` clears BIOS leftovers and adjusts latency/IRQ/burst bits.
- Risks/study notes: timing tables are hard-coded and partly selected by raw I/O probing (`inb(pci_resource_start(...,4))`); 6210 serialization hints at controller-wide contention; cable detection varies from fixed 40-wire to a single config-bit test.

## `sources/bpf-next/drivers/ata/pata_atiixp.c`
- Purpose/integration: ATI/AMD IXP PCI PATA driver for libata BMDMA, with custom UDMA start/stop bookkeeping and optional dummy secondary port handling.
- Key symbols/config: `atiixp_set_pio_timing()` and `atiixp_set_dmamode()` program a small ATI timing register block under `atiixp_lock`; `atiixp_bmdma_start()/stop()` toggle per-device UDMA-control bits around DMA transactions; `atiixp_cable_detect()` follows BIOS-programmed UDMA mode heuristics, with a DMI override for boards using onboard PATA-to-SATA bridges.
- Risks/study notes: cable detection is indirect rather than physical; SB600 (`PCI_DEVICE_ID_ATI_IXP600_IDE`) disables the secondary port by substituting `ata_dummy_port_info`; mode programming assumes the global spinlock is sufficient for both channels.

## `sources/bpf-next/drivers/ata/pata_atp867x.c`
- Purpose/integration: MMIO-based libata PCI driver for Artop/Acard ATP867x four-channel UDMA133 controllers, building a custom `ata_host` rather than using generic PCI init helpers.
- Key symbols/config: `struct atp867x_priv` caches per-port MMIO addresses for DMA/PIO speed registers and a `pci66mhz` flag; `atp867x_set_piomode()/set_dmamode()` write those MMIO timing registers directly; `atp867x_ata_pci_sff_init_host()` maps BAR0, assigns all four ports, and calls `atp867x_fixup()` to initialize latency, port speed, preread, burst, and UDMA5 safety bits.
- Risks/study notes: master/slave DMA timing is encoded in shared bytes, so per-port private register pointers matter; cable detect is mostly “unknown” except for subsystem overrides; the host only maps BAR0 and ignores ROM BAR explicitly.

## `sources/bpf-next/drivers/ata/pata_buddha.c`
- Purpose/integration: PIO-only libata driver for Amiga Zorro Buddha, Catweasel, and X-Surf PATA boards, using legacy ATA SFF ops with board-specific MMIO layouts.
- Key symbols/config: `pata_buddha_data_xfer()` performs raw 16-bit PIO transfers including odd-byte handling; `pata_buddha_set_mode()` forces every device to `XFER_PIO_0` without reprogramming hardware; per-port `private_data` stores an IRQ latch address used by `pata_buddha_irq_check()` and optionally `pata_xsurf_irq_clear()`.
- Risks/study notes: X-Surf is manually probed from `late_initcall()` because normal modalias matching conflicts with `zorro8390`; resource acquisition for X-Surf’s second window ignores the failure body; no DMA or dynamic timing management exists.

## `sources/bpf-next/drivers/ata/pata_cmd640.c`
- Purpose/integration: PCI-only CMD640 PATA driver using libata SFF PIO paths; it explicitly avoids the controller’s risky FIFO/prefetch behavior and handles the shared-timing secondary channel in software.
- Key symbols/config: `struct cmd640_reg` tracks the last-selected secondary device and cached `DRWTIM23` values; `cmd640_set_piomode()` computes timings with `ata_timing_compute()` and writes primary timings directly while caching secondary timings; `cmd640_qc_issue()` reloads secondary timing on device switches; `cmd640_hardware_init()` disables FIFO-like features and sets conservative burst/cycle registers.
- Risks/study notes: only PIO is supported; channel 1 timing state is mutable at command-issue time, so unexpected parallelism would be hazardous; IRQ presence is read from PCI config space rather than a normal ATA status register.

## `sources/bpf-next/drivers/ata/pata_cmd64x.c`
- Purpose/integration: Family driver for CMD643/646/648/649 PCI PATA controllers, choosing different IRQ and UDMA behaviors per revision while using libata BMDMA for the capable parts.
- Key symbols/config: `cmd64x_set_timing()` handles PIO/MWDMA timing encoding across a non-uniform register layout; `cmd64x_set_dmamode()` layers UDMA-specific register bits on top; separate port op tables select CFR/ARTTIM23 vs MRDMODE interrupt handling and 40-wire vs cable-detect behavior; `cmd64x_fixup()` normalizes latency and MRDMODE.
- Risks/study notes: revision-specific behavior for CMD646 is dense and easy to misread; enabled-port detection can be bypassed on Mobility bridge systems because CNTRL bits are unreliable there; `cmd646r1_bmdma_stop()` suggests unresolved DMA-stop quirks.

## `sources/bpf-next/drivers/ata/pata_cs5520.c`
- Purpose/integration: Experimental libata driver for Cyrix CS5510/CS5520, reflecting hardware that bus-masters while the drive itself stays in PIO mode, so the driver only tunes PIO timings and uses “dumb” BMDMA prep.
- Key symbols/config: `cs5520_pio_clocks[]` feeds `cs5520_set_timings()` which writes command/read/write timing bytes in PCI config space; probe manually maps legacy primary/secondary command/control ports plus BMDMA BAR2, enables DMA mode if BIOS disabled it, and requests IRQ14/15 per port.
- Risks/study notes: the comments explicitly call the driver experimental and note protocol mismatches between apparent DMA support and real drive programming; there is no `set_dmamode()` despite BMDMA ops; suspend/resume is custom because the chip is not treated as a pure ATA function.

## `sources/bpf-next/drivers/ata/pata_cs5530.c`
- Purpose/integration: Libata BMDMA driver for the Cyrix/NS/AMD CS5530 companion, with chipset initialization spread across multiple PCI functions and per-port timing registers located near the BMDMA window.
- Key symbols/config: `cs5530_port_base()` derives the timing register block from `bmdma_addr`; `cs5530_set_piomode()` and `cs5530_set_dmamode()` write 32-bit timing words, with the DMA path tracking the last programmed device in `ap->private_data`; `cs5530_qc_issue()` reloads DMA timing only when switching between UDMA and MWDMA devices.
- Risks/study notes: `cs5530_init_chip()` walks all Cyrix PCI devices to find master/legacy functions and programs a large set of bridge registers, so probe depends on broader platform topology; Palmax DMI detection downgrades the secondary port to PIO-only.

## `sources/bpf-next/drivers/ata/pata_cs5535.c`
- Purpose/integration: Geode CS5535 single-channel libata BMDMA driver, programming timing through model-specific registers instead of normal PCI config space.
- Key symbols/config: `cs5535_set_piomode()` writes PIO command/data timings with `wrmsr()` and preserves the PIO “format 1” flag in the DMA MSR; `cs5535_set_dmamode()` selects from fixed UDMA/MWDMA timing tables; cable detection is a single PCI config bit at `0x48`; probe always exposes only the primary port and uses `ata_dummy_port_info` for the second.
- Risks/study notes: architecture dependence is explicit via `<asm/msr.h>`; there is no chipset init path beyond generic libata setup, so correctness assumes firmware exposed the IDE function sanely; only one ATA channel is supported in this file.

## `sources/bpf-next/drivers/ata/pata_cs5536.c`
- Purpose/integration: CS5536 libata PCI driver with an abstraction layer that can program either virtualized PCI timing dwords or the real Geode MSRs, primarily to survive broken BIOS register emulation.
- Key symbols/config: module param `msr` forces MSR access on 32-bit x86; `cs5536_read()/write()` always use full dword accesses; `cs5536_set_piomode()` updates `DTC` and `CAST`, `cs5536_set_dmamode()` updates `ETC`, and `cs5536_cable_detect()` checks `IDE_CFG_CABLE`; a DMI quirk swaps to `no_udma_info`.
- Risks/study notes: only the primary port is ever exposed; non-x86_32 builds compile out real MSR access; timing correctness depends on the `CFG/DTC/CAST/ETC` register model rather than the libata generic PCI helpers.

## `sources/bpf-next/drivers/ata/pata_cypress.c`
- Purpose/integration: PCI libata driver for the CY82C693/Contaq controller, optionally enabling MWDMA while keeping the register programming model very small and chipset-specific.
- Key symbols/config: `enable_dma` module param toggles whether `info.mwdma_mask` is set; `cy82c693_set_piomode()` writes address/data/8-bit timings directly to PCI config space; `cy82c693_set_dmamode()` uses “magic” indexed I/O ports `0x22/0x23` to select MWDMA mode and timeout values; only devfn 1 is accepted.
- Risks/study notes: the secondary channel is explicitly unsupported and replaced with `ata_dummy_port_info`; DMA mode programming uses undocumented low I/O ports and fixed magic constants, so portability/debuggability is poor.

## `sources/bpf-next/drivers/ata/pata_efar.c`
- Purpose/integration: Libata PCI driver for an EFAR PIIX4-like controller with widened UDMA fields and UDMA66 support, using standard BMDMA init with parallel scan.
- Key symbols/config: `efar_pre_reset()` checks per-port enable bits in config bytes `0x41/0x43`; `efar_set_piomode()` and `efar_set_dmamode()` are PIIX-style timing encoders protected by `efar_lock`, with separate handling for master/slave timing registers and UDMA enable bits; `efar_cable_detect()` reads config byte `0x47`.
- Risks/study notes: comments emphasize similarity to Intel PIIX but not full identity, so register semantics come from clone behavior; ATAPI devices inherit the generic libata flow and there are no explicit ATAPI quirks here.

## `sources/bpf-next/drivers/ata/pata_ep93xx.c`
- Purpose/integration: Highly customized platform libata driver for Cirrus EP93xx PATA, implementing software-timed PIO register strobes and optional DMAengine-backed UDMA transfers instead of relying on generic ATA register semantics.
- Key symbols/config: `struct ep93xx_pata_data` stores MMIO base, calculated `ata_timing`, IORDY use, and separate RX/TX DMA channels; many `ata_sff` callbacks are reimplemented (`tf_load`, `tf_read`, `exec_command`, `dev_select`, `softreset`, `data_xfer`, `bmdma_*`); probe decides max UDMA from `soc_device_match(ep93xx_soc_table)` and only enables UDMA when both DMA channels exist.
- Risks/study notes: timing loops assume a 200 MHz CPU and approximate delays in software, so marginal hardware timing is a central study point; MWDMA is absent despite DMAengine usage; reset/device-detect logic is local and more complex than standard libata paths.

## `sources/bpf-next/drivers/ata/pata_falcon.c`
- Purpose/integration: PIO-only platform driver for Atari Falcon and Q40/Q60 PATA interfaces, using standard SFF libata with custom word-swapping data transfers.
- Key symbols/config: module param `data_swab` encodes per-drive byte-swap policy; `pata_falcon_data_xfer()` chooses swapped vs normal raw I/O based on drive number and whether the request is passthrough; `pata_falcon_set_mode()` forces all devices to PIO0; probe handles both pure-MMIO Falcon layouts and Q40 I/O-resource layouts, and falls back to polling if no IRQ resource exists.
- Risks/study notes: swap behavior depends on both `ap->private_data` and SCSI request type, so block-vs-passthrough differences matter; no hardware timing is programmed; IRQ-less mode is explicitly supported.

## `sources/bpf-next/drivers/ata/pata_ftide010.c`
- Purpose/integration: Platform libata BMDMA driver for the Faraday FTIDE010, with optional Gemini SATA-bridge coordination when instantiated on Cortina Gemini SoCs.
- Key symbols/config: `struct ftide010` stores MMIO base, PCLK, cable types, and Gemini routing flags; `ftide010_set_piomode()` and `ftide010_set_dmamode()` program compact timing bytes and per-device 50/66 MHz UDMA clock selection; `ftide010_qc_issue()` reapplies DMA timing when switching between master/slave because `CLK_MOD` and MWDMA timing registers are shared.
- Risks/study notes: Gemini support mutates global `pata_ftide010_port_ops` at runtime and conditionally starts/stops external SATA bridges, so multi-instance behavior deserves scrutiny; cable detection is synthetic on Gemini and otherwise defaults to PATA40 rather than probing hardware.

## `sources/bpf-next/drivers/ata/pata_gayle.c`
- Purpose/integration: PIO-only platform driver for the Amiga Gayle IDE controller, with separate port-op tables for A1200-style explicit IRQ acknowledgement and A4000-style simpler handling.
- Key symbols/config: `pata_gayle_data_xfer()` is a raw 16-bit transfer helper; `pata_gayle_set_mode()` forces all devices to PIO0; `pata_gayle_irq_check()` and `pata_gayle_irq_clear()` use an external IRQ port stored in `ap->private_data`; probe fills a fixed Amiga register layout from platform data.
- Risks/study notes: hardware differences are encoded entirely in platform data (`explicit_ack`, base, irqport) and two ops tables; no timing negotiation or DMA path exists; IRQ clear performs both status read and magic write.

## `sources/bpf-next/drivers/ata/pata_hpt366.c`
- Purpose/integration: Libata PCI driver for HighPoint HPT366/HPT368 UDMA66 controllers, selecting register timing tables from measured PCI clock assumptions and applying per-drive mode filters.
- Key symbols/config: `struct hpt_clock` tables (`hpt366_25/33/40`) map transfer mode to a packed 32-bit timing word; `hpt366_filter()` blocks DMA/UDMA for specific ATA model strings and disables DMA entirely for ATAPI; `hpt366_set_mode()` writes timing dwords while masking feature-specific bits; host private data stores the chosen timing table.
- Risks/study notes: only revisions `<= 2` are accepted, with later chips delegated elsewhere; cable detection is per-function because each channel lives on a separate PCI function; chipset init force-enables both channels if BIOS enabled either, which is a deliberate hardware workaround.
