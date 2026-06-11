## `sources/bpf-next/drivers/ata/pata_sc1200.c`
- Purpose: libata PCI PATA driver for NS/AMD SC1200; programs chipset-specific PIO/DMA timings and works around shared DMA mode state.
- Key symbols/config: `sc1200_clock()` reads legacy I/O ports `0x903C/0x903D/0x901E` to infer 33/48/66 MHz; `sc1200_set_piomode()` and `sc1200_set_dmamode()` write PCI config timing words at `0x40 + 0x10 * port`; `sc1200_qc_issue()` reloads DMA timings when switching between master/slave with different UDMA/MWDMA class; `sc1200_qc_defer()` serializes both channels.
- Dependencies/integration: built on `ata_bmdma_port_ops`, `ata_pci_bmdma_init_one()`, and libata queue/defer hooks; host template uses `LIBATA_DUMB_MAX_PRD`, matching the comment that custom DMA cleanup is still missing.
- Risks/study notes: timing tables are hard-coded and selected from chipset clock plus format bit; use of direct `inb/inw` “magic registers” is highly hardware-specific; comments explicitly note unfinished mode filtering and DMA cleanup, so error paths and mixed-mode behavior deserve scrutiny.

## `sources/bpf-next/drivers/ata/pata_sch.c`
- Purpose: minimal libata PCI driver for Intel SCH PATA controllers.
- Key symbols/config: timing registers `D0TIM`/`D1TIM`; masks `PM`, `MDM`, `UDM`, `PPE`, `USD`; `sch_set_piomode()` sets PIO mode and enables prefetch/posting only for `ATA_DEV_ATA`; `sch_set_dmamode()` toggles between synchronous UDMA and MWDMA fields in the same dword.
- Dependencies/integration: inherits `ata_bmdma_port_ops`, registers through `ata_pci_bmdma_init_one()`, and exposes a single `ata_port_info` with `PIO4`, `MWDMA2`, `UDMA5`.
- Risks/study notes: no custom reset/error logic, no cable detection beyond `ata_cable_unknown`, and no per-revision quirks; correctness depends on datasheet register semantics staying simple.

## `sources/bpf-next/drivers/ata/pata_serverworks.c`
- Purpose: ServerWorks OSB4/CSB5/CSB6/HT1000 PATA driver with substantial chipset/revision/vendor-specific policy.
- Key symbols/config: `serverworks_cable_detect()` dispatches through `cable_detect[]`; `serverworks_osb4_filter()` disables UDMA for ATA disks on OSB4; `serverworks_csb_filter()` blacklists specific Seagate models from UDMA5; `serverworks_set_piomode()`/`serverworks_set_dmamode()` write several PCI config bytes/words; `serverworks_fixup_*()` modify bridge/IDE control registers and choose UDMA level by revision.
- Dependencies/integration: two libata personalities share most logic: OSB4 uses dumb BMDMA prep and smaller SHT, CSB uses normal BMDMA; `serverworks_init_one()` selects among four `ata_port_info` templates via PCI ID and fixup result.
- Risks/study notes: many undocumented/NDA-era register tweaks, `BUG()` if cable table lookup fails, and behavior changes based on subsystem vendor and bridge function; resume path reruns fixups, so these register writes are assumed volatile and essential.

## `sources/bpf-next/drivers/ata/pata_sil680.c`
- Purpose: SIL680 PATA driver supporting both legacy I/O-port operation and a faster MMIO path.
- Key symbols/config: helper address mappers `sil680_selreg()`/`sil680_seldev()` compute PCI config offsets; `sil680_set_piomode()` shares taskfile timing across device pair and enables IORDY; `sil680_set_dmamode()` chooses between 100/133 MHz UDMA tables based on register `0x8A`; `sil680_sff_exec_command()` uses MMIO readback to flush posted writes; `sil680_init_chip()` forces clocking mode and seeds default timing registers.
- Dependencies/integration: inherits `ata_bmdma32_port_ops`; `sil680_init_one()` conditionally allocates a manual `ata_host` and programs `ioaddr` fields from BAR5, otherwise falls back to `ata_pci_bmdma_init_one()`.
- Risks/study notes: MMIO enablement is effectively PPC/Cell-specific via `CONFIG_PPC` and BAR presence; clock-state handling is critical because it changes advertised `udma_mask`; comments mention TODO around command FIFO/LBA28-only optimization.

## `sources/bpf-next/drivers/ata/pata_sis.c`
- Purpose: broad SiS PATA family driver spanning pre-UDMA through UDMA133 variants with multiple register layouts.
- Key symbols/config: chipset classification is dynamic in `sis_init_one()` by scanning host bridges, unmasking concealed IDs, and checking revisions; multiple timing writers exist (`sis_old_set_piomode`, `sis_100_set_piomode`, `sis_133_set_piomode`, plus matching DMA functions); cable detection differs for 66/100-era vs 133-era hardware; `sis_fixup()` applies register-layout, latency, and compatibility adjustments.
- Dependencies/integration: several `ata_port_operations` and `ata_port_info` instances encode chipset families; shared symbol `sis_info133_for_sata` is exported for the SiS180 SATA driver, so this file defines cross-driver configuration ABI.
- Risks/study notes: code relies on opaque chipset IDs, hidden bridge probing, and remapped config-register base selection (`0x40` vs `0x70`); some MWDMA support is explicitly “NOT SUPPORTED YET” on certain generations; there is a suspicious `pci_write_config_byte(pdev, port, t1)` in `sis_133_set_piomode()` after reading a dword, worth verifying against upstream intent.

## `sources/bpf-next/drivers/ata/pata_sl82c105.c`
- Purpose: Winbond/SL82C105 PATA driver that works around shared PIO/DMA timing registers and a fragile DMA engine.
- Key symbols/config: `sl82c105_configure_piomode()` and `_configure_dmamode()` rewrite the same timing word at `0x44 + ...`; `sl82c105_reset_engine()` toggles test register `0x7E`; `sl82c105_bmdma_start()` and `_stop()` switch timing to DMA for transfer, reset engine, then restore PIO timing; `sl82c105_qc_defer()` serializes host-wide due to reset bug.
- Dependencies/integration: built atop `ata_bmdma_port_ops` with custom `bmdma_start/stop`, `qc_defer`, pre-reset enable-bit check, and IRQ check against PCI config register `0x40`.
- Risks/study notes: DMA availability is gated by companion bridge revision from function 0 (`sl82c105_bridge_revision()`); comments document controller errata and an assumption that every `bmdma_start()` is paired with `bmdma_stop()`.

## `sources/bpf-next/drivers/ata/pata_triflex.c`
- Purpose: Compaq TriFlex PATA driver for controllers whose per-device timings must be actively switched between PIO and DMA use.
- Key symbols/config: `triflex_load_timing()` maps transfer mode constants directly to 16-bit timing values stored in config dwords `0x70/0x74`; `triflex_bmdma_start()` loads DMA timing just before transfer, `triflex_bmdma_stop()` restores PIO timing; `triflex_prereset()` checks per-port enable bits at config `0x80`.
- Dependencies/integration: small libata BMDMA driver using only `PIO4` and `MWDMA2`; initialization is fully delegated to `ata_pci_bmdma_init_one()`.
- Risks/study notes: undocumented hardware, no UDMA support, and timing switch correctness depends on DMA start/stop sequencing; invalid mode values hit `BUG()`.

## `sources/bpf-next/drivers/ata/pata_via.c`
- Purpose: feature-rich VIA PATA driver that identifies southbridge generation via ISA bridge revision and applies many family quirks.
- Key symbols/config: `via_isa_bridges[]` is the core chipset table carrying human name, revision range, `udma_mask`, and quirk flags (`VIA_BAD_PREQ`, `VIA_BAD_AST`, `VIA_SATA_PATA`, etc.); `via_do_set_mode()` computes timings with libata’s `ata_timing_compute()` and programs setup/8-bit/drive/UDMA registers; `via_mode_filter()` blacklists a Transcend SSD on 82C586 and disables ATAPI DMA on known-bad systems; `via_tf_load()` preserves device register across ctl/IEN updates using `struct via_port.cached_device`.
- Dependencies/integration: libata BMDMA driver with optional 32-bit data xfer path (`via_port_ops_noirq`), DMI-based cable and ATAPI quirks, and controller fixups for FIFO/66 MHz clock state during probe and resume.
- Risks/study notes: controller identity comes from a separate bridge, not the IDE function; some chips lack enable bits or use SATA/PATA combo semantics; bad address-setup timing handling is encoded as a quirk flag, so timing bugs likely surfaced historically.

## `sources/bpf-next/drivers/ata/pdc_adma.c`
- Purpose: Pacific Digital ADMA driver implementing packet-based DMA for ATA disks while forcing PIO for unsupported protocols, especially ATAPI.
- Key symbols/config: ADMA register model uses BAR4 MMIO; `struct adma_port_priv` stores a coherent command packet buffer; `adma_qc_prep()` builds a CPB plus PRD chain manually in `pp->pkt`; `adma_qc_issue()` chooses ADMA packet vs MMIO taskfile path; interrupt handling is split into `adma_intr_pkt()` and `adma_intr_mmio()`.
- Dependencies/integration: inherits from `ata_sff_port_ops` rather than BMDMA ops; custom engine reset/reinit, SCR-like register access through direct MMIO, and explicit DMA-engine programming replace generic libata DMA helpers.
- Risks/study notes: `adma_check_atapi_dma()` hard-disables ATAPI DMA; PRD lengths are stored shifted by 3 in the packet format, so alignment assumptions matter; state transitions (`idle/pkt/mmio`) are central to interrupt correctness.

## `sources/bpf-next/drivers/ata/sata_dwc_460ex.c`
- Purpose: platform driver for Synopsys DesignWare SATA on AMCC 460ex-class systems, combining libata with Linux DMAengine and optional legacy DW DMA glue.
- Key symbols/config: `struct sata_dwc_device` and `struct sata_dwc_device_port` track controller state, active tags, DMA descriptors, and PHY; SCRs are memory-mapped and exposed through `sata_dwc_scr_read/write`; `sata_dwc_qc_issue()` handles both NCQ and non-NCQ, constructing DMAengine transfers in `dma_dwc_xfer_setup()`; interrupt path `sata_dwc_isr()` has separate handling for controller error, NEWFP (FPDMA start), NCQ completion, and non-NCQ completion.
- Dependencies/integration: platform/OF driver, optional `CONFIG_SATA_DWC_OLD_DMA` support, `phy` framework, `dma_request_chan()`/DMAengine, and libata SFF/BMDMA hooks; hardreset reenables interrupts and reprograms DMA controller state.
- Risks/study notes: comments admit NCQ is not handled correctly and queue depth is effectively constrained despite `ATA_FLAG_NCQ`; DMA completion requires two interrupt sources to align; the driver maintains its own `sactive_issued/queued`, making tag accounting a key study point.

## `sources/bpf-next/drivers/ata/sata_fsl.c`
- Purpose: Freescale platform SATA controller driver with native command slot/descriptor management, PMP/NCQ support, and sysfs-tunable interrupt coalescing.
- Key symbols/config: large hardware model with host registers (`CQ`, `CA`, `CC`, `CE`, `HCONTROL`, `HSTATUS`, `ICC`) and per-command structures (`cmdhdr_tbl_entry`, `command_desc`, `prde`); `sata_fsl_qc_prep()` builds CFIS/ACMD/PRDT into coherent memory and sets command headers; `sata_fsl_qc_issue()` writes queue bits directly; reset path uses custom `sata_fsl_hardreset()` and `sata_fsl_softreset()` sequences; sysfs attrs `intr_coalescing` and `rx_watermark` expose hardware tuning.
- Dependencies/integration: platform/OF driver using libata PMP port ops; coherent DMA memory per port; host-private register windows (`hcr_base`, `ssr_base`, `csr_base`); suspend/resume restores controller state and CHBA.
- Risks/study notes: several paths manage controller state very manually, including command completion via `CC`; error handling distinguishes fatal controller errors from single-device errors and PMP routing; probe appears to ignore the return value of `ata_host_activate()`, which is worth verifying as an integration bug or historical artifact.

## `sources/bpf-next/drivers/ata/sata_gemini.c`
- Purpose: control-plane driver for the Cortina Gemini SATA bridge/mux that sits between Gemini ATA controllers and optional SATA PHY bridges.
- Key symbols/config: `struct sata_gemini` stores mux mode, clock handles, and whether IDE pins / SATA bridge are enabled; global singleton `sg_singleton` is exported to other drivers; muxing is configured through syscon register `GEMINI_GLOBAL_MISC_CTRL` using `GEMINI_IDE_IOMUX_*`; `gemini_sata_start_bridge()` enables the relevant PCLK and waits for PHY ready via bridge control/status registers.
- Dependencies/integration: OF platform driver, `syscon`/`regmap`, pinctrl state `"ide"`, common clock framework, and exported symbols for sibling ATA driver(s) using this bridge.
- Risks/study notes: singleton design means only one bridge instance is supported; bridge availability depends on DT booleans and mux mode legality; starting a bridge leaves clocks running only if PHY came up successfully.

## `sources/bpf-next/drivers/ata/sata_gemini.h`
- Purpose: small public header defining the Gemini bridge interface shared with other ATA code.
- Key symbols/config: opaque `struct sata_gemini`, `enum gemini_muxmode`, and exported helpers to acquire the singleton, check whether a given ATA controller is bridged, query mux mode, and start/stop a bridge.
- Dependencies/integration: this header is the cross-file API contract for Gemini bridge consumers; implementation lives in `sata_gemini.c`.
- Risks/study notes: API is intentionally minimal and stateful; consumers must handle `ERR_PTR(-EPROBE_DEFER)` from `gemini_sata_bridge_get()` and the possibility that a controller is not bridged in mux modes 2 or 3.

## `sources/bpf-next/drivers/ata/sata_highbank.c`
- Purpose: Calxeda Highbank AHCI platform variant with custom combo-PHY handling and SGPIO enclosure LED support.
- Key symbols/config: `port_data[]` maps SATA ports to PHY lanes/devices and TX attenuation; combo PHY access uses CR register protocol (`combo_phy_read/write()`); `ahci_highbank_hardreset()` overrides AHCI hardreset to retry link bring-up aggressively and adjust PHY RX/TX overrides; `ecx_transmit_led_message()` bit-bangs SGPIO lines from EM LED messages.
- Dependencies/integration: extends generic `ahci_ops` and AHCI platform setup, adds enclosure-management flags in `highbank_set_em_messages()`, uses GPIO descriptors for SGPIO, and parses PHY layout from OF properties like `calxeda,port-phys` and `calxeda,tx-atten`.
- Risks/study notes: many globals (`port_data`, spinlocks) imply shared PHY/SGPIO hardware; hardreset retry policy is explicitly a workaround for unreliable Gen3 bring-up; LED mapping depends on DT-provided slot ordering and extra pre/post clocks.

## `sources/bpf-next/drivers/ata/sata_inic162x.c`
- Purpose: Initio 162x SATA driver using controller-specific IDMA, but the file itself warns that support is broken and prone to data corruption.
- Key symbols/config: hardware is modeled with `inic_cpb`, `inic_prd`, and `inic_pkt`; `inic_qc_prep()` fills one packet per command and points a CPB lookup table at it; `inic_qc_issue()` starts IDMA directly; custom SCR access uses `PORT_SCR`; hardreset is controller-specific via `IDMA_CTL_RST_ATA` because SRST/SControl reset do not yield valid signatures.
- Dependencies/integration: PCI libata SATA driver using `sata_port_ops`, custom interrupt handler `inic_interrupt()`, and coherent DMA allocations for packet plus CPB table; resume reinitializes controller state if waking from suspend.
- Risks/study notes: production risk is explicit in comments and probe logs; result taskfile reporting is incomplete (`inic_qc_fill_rtf()` only trusts status/error); error handling depends on CPB response flags and port IRQ bits, so understanding corruption scenarios starts there.
