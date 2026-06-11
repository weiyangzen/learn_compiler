# Research: sources/bpf-next/drivers/ata/sata_uli.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_uli.c`
Purpose: compact PCI/libata driver for ULi SATA controllers, mostly standard SFF/BMDMA plus controller-specific SCR access through PCI config space. Important symbols/config: `struct uli_priv` with `scr_cfg_addr[]`, board IDs `uli_5289/5287/5281`, and manual address setup for extra ports on `5287`. Dependencies/integration: uses `ata_pci_sff_init_host()`, `ata_pci_bmdma_init()`, standard libata BMDMA interrupt handling, and PCI config reads/writes for SCRs. Risks: only `SCR_STATUS/ERROR/CONTROL` are exposed, hardreset is disabled with `ATA_OP_NULL`, and the 4-port `5287` path manually composes extra port MMIO/BMDMA addresses, increasing maintenance risk. Study notes: the first two ports are initialized by generic PCI SFF helpers; the last two on `5287` are bolted on explicitly after probe.
