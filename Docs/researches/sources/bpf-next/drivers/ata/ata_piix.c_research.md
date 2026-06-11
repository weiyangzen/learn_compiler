# Research: sources/bpf-next/drivers/ata/ata_piix.c

Source group: `group-001042-925168f34861`
Grouped report: `Docs/researches/groups/group-001042-925168f34861_research.md`

## `sources/bpf-next/drivers/ata/ata_piix.c`
Purpose: Intel PIIX/ICH ATA driver covering a large matrix of legacy PATA and IDE-mode SATA controllers, plus many platform- and chipset-specific errata workarounds.

Important symbols/configuration: large `piix_pci_tbl[]` maps PCI IDs to `enum piix_controller_ids`; `piix_port_info[]` encodes per-generation capabilities/flags/ops; `struct piix_host_priv` stores SATA port mapping, saved IOCFG, and optional SIDPR MMIO; `PIIX_FLAG_CHECKINTR`, `PIIX_FLAG_SIDPR`, `PIIX_FLAG_PIO16`, `PIIX_HOST_BROKEN_SUSPEND` drive quirks. SATA topology is decoded through `piix_map_db` tables (`ich5_map_db`, `ich6_map_db`, etc.). Module param `prefer_ms_hyperv` can suppress ATA device scan in Hyper-V guests.

Dependencies: libata PATA and SATA helpers, PCI config-space programming, DMI for machine quirks, tracing (`trace_ata_bmdma_status`), PM suspend/resume hooks, and optional Hyper-V config guards.

Integration role: probe flow in `piix_init_one()` clones a template from `piix_port_info`, enables PCI, saves `PIIX_IOCFG`, disables AHCI on certain dual-mode hardware (`piix_disable_ahci()`), derives combined-mode SATA/PATA mapping via `piix_init_sata_map()`, prepares a BMDMA host, optionally initializes SIDPR-backed SCR access (`piix_init_sidpr()`), applies DMI/IOCFG/poweroff quirks, disables DMA on 450NX errata systems, and activates the host through libata. Port ops layer hardware behavior: PATA timing programming (`piix_set_timings()`, `piix_set_piomode()`, `do_pata_set_dmamode()`), VMware DMA status masking, Intel cable detection, SIDPR SCR access, and custom suspend/resume handling for broken laptops.

Risks: this file mutates shared static `piix_port_info[ent->driver_data].flags` in the broken-poweroff quirk path, which affects global driver state for later probes; timing setup relies on exact PCI bitfields and a global spinlock, so mistakes are controller-wide; SATA combined-mode map decoding can downgrade some ports to IDE or reserve them; many behavior changes hinge on DMI matches and vendor-specific subsystem IDs.

Study notes: the key concepts are: 1) controller ID table selects capability template, 2) SATA map DB translates chipset strap/config bits into logical ports, 3) port ops specialize libata for either legacy PATA timing registers or IDE-mode SATA SCR access. This file is a strong example of Linux storage drivers encoding years of errata and OEM quirks directly in probe and PM paths.
