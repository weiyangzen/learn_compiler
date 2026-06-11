# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.h`
Defines the core `hinic3_hwdev` and PCI/auxiliary-device wrapper types plus cross-service event enums. Important symbols are `struct hinic3_pcidev`, `struct hinic3_hwdev`, `struct hinic3_event_info`, `struct hinic3_adev`, and event type enums for COMM/NIC faults. It integrates PCI ownership, auxiliary subdevice exposure, and subsystem pointers in one shared object. Risks are lifetime coupling between hwdev, auxiliary devices, and workqueues; study note: this header is the ownership map for the rest of the code.
