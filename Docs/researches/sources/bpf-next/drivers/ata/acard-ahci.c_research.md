# Research: sources/bpf-next/drivers/ata/acard-ahci.c

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/ata/acard-ahci.c`
- **Purpose:** PCI libata driver for the ACard ATP8620 AHCI variant.
- **Important symbols/config:** `acard_ops`, `acard_ahci_qc_prep()`, `acard_ahci_qc_fill_rtf()`, `acard_ahci_port_start()`, `acard_ahci_init_one()`, PCI ID table `{ ARTOP, 0x000d }`.
- **Dependencies:** libata, shared AHCI helpers (`ahci.h`), PCI/PM/DMA/scsi subsystems.
- **Integration role:** Specializes generic AHCI behavior for ACard quirks: no NCQ (`AHCI_HFLAG_NO_NCQ`), custom received-FIS sizing, custom SG/EOT handling, and tailored suspend/resume flow.
- **Risks:** Hardware-specific SG setup is the main quirk surface: `acard_ahci_fill_sg()` must set EOT and respect segment limits. Resume path depends on AHCI controller reset/init sequencing and BIOS/PM flags.
- **Study notes:** Read `acard_ahci_qc_prep()` and `acard_ahci_port_start()` first; they show nearly all device-specific divergence from stock AHCI behavior.
