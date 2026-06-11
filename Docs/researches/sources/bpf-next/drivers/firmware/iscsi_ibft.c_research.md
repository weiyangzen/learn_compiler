# Research: sources/bpf-next/drivers/firmware/iscsi_ibft.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/iscsi_ibft.c`
Purpose: parse the iSCSI Boot Firmware Table and expose it through the generic iSCSI boot sysfs interface. Important symbols are the local iBFT structure definitions, `ibft_attr_show_*()` formatters, per-field visibility checkers, `ibft_check_device()`, `ibft_create_kobject()`, `ibft_register_kobjects()`, and ACPI/ISA discovery glue. Dependencies: ACPI iBFT table layout, PCI lookup for NIC device links, and `iscsi_boot_sysfs` helper APIs. Integration role: firmware-to-sysfs bridge for initiator/NIC/target boot parameters. Risks/study notes: validation is partial; many offsets point back into the raw table, so malformed firmware can affect parsing; NIC device links assume PCI domain 0 only.
