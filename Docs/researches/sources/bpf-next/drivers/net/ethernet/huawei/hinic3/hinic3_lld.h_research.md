# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_lld.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_lld.h`
Small public header exposing LLD init/exit and auxiliary-device registration helpers. Important APIs are `hinic3_adev_get_hwdev`, `hinic3_adev_event_register`, and `hinic3_adev_event_unregister`. It integrates service drivers, especially the NIC auxiliary driver, with the core PCI-owned hwdev. Study note: this is the narrow service-facing interface above the common core.
