# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_lld.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_lld.c`
Provides the PCI low-level driver: PCI enable/request-region flow, BAR mapping, hwdev init, auxiliary device creation/removal, probe/remove/shutdown hooks, and the exported LLD init/exit entrypoints. Important symbols are the BAR index constants, `hinic3_mapping_bar`, `hinic3_probe`, `hinic3_attach_aux_devices`, and the `pci_driver` table. It depends on hwdev startup, capability checks for supported services, and Linux auxiliary bus support; this file is the kernel entry layer that spawns the NIC auxiliary device. Risks are BAR-layout assumptions for PF vs VF, ordering during detach/shutdown, and the busy-wait bit protocol in `hinic3_del_one_adev`; study note: this is where PCI device topology turns into service-specific drivers.
