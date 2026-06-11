# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_pci.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_pci.c`
PCI config-space mailbox backend using device IDs `PCI_DEVICE_ID_INTEL_CFG_MBOX_DEVID_{0,1}`, serializing transactions with a per-device mutex and replaying state on resume. It integrates with the common char device through `isst_if_cdev_register(ISST_IF_DEV_MBOX, ...)` and uses `isst_if_get_pci_dev()` to resolve the mailbox device per logical CPU; risk/study note: firmware error reporting is reduced to generic `-ENXIO`, and backend registration/unregistration assumes one active mailbox provider for the common frontend slot.
