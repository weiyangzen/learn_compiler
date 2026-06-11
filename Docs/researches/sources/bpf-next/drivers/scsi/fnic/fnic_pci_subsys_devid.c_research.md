# Research: sources/bpf-next/drivers/scsi/fnic/fnic_pci_subsys_devid.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_pci_subsys_devid.c`
Purpose: maps Cisco PCI subsystem IDs to marketing/model strings for logging and FDMI model reporting.

- Important symbols: `fnic_pcie_device_table[]` and `fnic_get_desc_by_devid()`.
- Data model: entries are `{device, desc, subsystem_device, subsys_desc}`; the lookup only succeeds when `pdev->device == PCI_DEVICE_ID_CISCO_VIC_FC`, then linearly scans for `subsystem_device`.
- Dependencies: `struct fnic_pcie_device` and PCI ID macros from `fnic.h`.
- Integration role: probe-time helper used by `fnic_main.c` to fill `fnic->subsys_desc` and emit device model logs.
- Risks: lookup uses `memcmp()` on `unsigned short` rather than direct comparison; linear search is fine for this small static table but is manual and easy to drift if IDs expand.
- Study notes: purely descriptive, not functional for I/O; useful when tracing how the driver populates FDMI identity fields.
