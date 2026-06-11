# Research: sources/bpf-next/drivers/ata/pata_acpi.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_acpi.c`
- Purpose/integration: PCI libata PATA driver that delegates transfer-mode discovery and timing programming to ACPI `_GTM/_STM`; it registers a generic IDE-class `pci_driver` and hands most I/O to `ata_pci_bmdma_init_one()`.
- Key symbols/config: `struct pata_acpi { gtm, last, mask[2] }` caches ACPI timing state and per-device mode masks; `pacpi_pre_reset()` requires an ACPI handle and seeds `gtm`; `pacpi_discover_modes()` probes ACPI-reported transfer masks; `pacpi_qc_issue()` lazily reprograms timings on device switches when `gtm.flags` says timings are shared.
- Risks/study notes: behavior depends heavily on firmware correctness; `pacpi_port_start()` probes both `ap->link.device[]` entries before normal attach completion; cable detection is inferred from ACPI masks rather than hardware sensing.
