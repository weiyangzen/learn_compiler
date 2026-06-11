# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_pcie.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_pcie.c`
Primary PCI transport driver for AMD MP2/SFH. It implements legacy and v2 register protocols, sensor start/stop commands, response polling, interrupt setup/clearing, DMI quirks (`sensor_mask_override`, `intr_disable`, Chromebook exclusion), sysfs `hpd` control, PM callbacks, and PCI probe/remove/shutdown. Important symbols: `amd_mp2_get_sensor_num()`, `mp2_select_ops()`, `amd_mp2_pci_probe()`, `sfh_init_work()`, and ops tables `amd_sfh_ops`/`amd_sfh_ops_v2`. Risks/study points: behavior is platform-specific and partially DMI-driven; initialization is async via workqueue, and SFH 1.1 devices bypass the legacy probe flow using `id->driver_data`.
