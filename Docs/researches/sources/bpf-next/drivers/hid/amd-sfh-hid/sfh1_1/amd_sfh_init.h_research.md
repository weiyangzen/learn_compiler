# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.h`
Small 1.1 entry header declaring `struct amd_sfh1_1_ops`, `amd_sfh1_1_init()`, `amd_sfh_toggle_hpd()`, and a static ops instance `sfh1_1_ops`. Integration role is to let PCI probe attach a version-specific initializer through `pci_device_id.driver_data`. Risk/study point: the static ops object is used as an out-of-band runtime selector, so misbinding PCI IDs would redirect the whole driver stack.
