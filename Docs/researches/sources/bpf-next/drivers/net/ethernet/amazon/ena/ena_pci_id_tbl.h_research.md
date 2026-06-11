# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_pci_id_tbl.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_pci_id_tbl.h`
- Purpose: PCI vendor/device ID table for ENA PF/VF and LLQ-capable variants.
- Important symbols: Amazon vendor ID fallback define, ENA device ID defines, `ENA_PCI_ID_TABLE_ENTRY`, and `ena_pci_tbl[]`.
- Dependencies: expects PCI macros/types from surrounding includes in the consumer source (`ena_netdev.c`).
- Integration role: `ena_netdev.c` registers this table via `MODULE_DEVICE_TABLE` and `pci_driver.id_table`, making it the probe-match source.
- Risks: minimal logic here; the main maintenance risk is stale or incomplete device IDs.
- Study notes: useful mainly for identifying supported hardware SKUs and LLQ-specific IDs.
