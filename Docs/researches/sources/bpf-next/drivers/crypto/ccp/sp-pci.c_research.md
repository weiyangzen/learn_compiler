# Research: sources/bpf-next/drivers/crypto/ccp/sp-pci.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sp-pci.c`
- Purpose: PCI bus driver for AMD Secure Processor devices. It identifies hardware variants, maps BARs, sets DMA masks, acquires MSI-X/MSI, selects the master PSP device, and publishes PSP-related sysfs groups.
- Important symbols: MSI helpers, master-selection logic (`psp_set_master`, `psp_get_master`, `psp_clear_master`), firmware/security sysfs groups, generation-specific `psp_vdata` tables, `dev_vdata[]`, and `sp_pci_table[]`.
- Dependencies/integration: ties PCI IDs to `sp_dev_vdata`, then into `sp_init()`. Sysfs uses `psp_security_attr_group` and local firmware-version attributes. PSP/TEE/platform-access register layouts are encoded here.
- Risks: the register-offset tables are the hardware truth for many generations; bad mappings would silently break mailbox or sysfs behavior. Master-device choice is based on domain/bus/slot/function ordering.
- Study notes: this is the main hardware-configuration file for x86 platforms. The vdata tables are worth studying as a compact compatibility matrix.
