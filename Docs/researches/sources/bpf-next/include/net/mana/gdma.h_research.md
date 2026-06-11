# Research: sources/bpf-next/include/net/mana/gdma.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mana/gdma.h`
Purpose: primary hardware protocol and queue/memory abstraction header for Microsoft MANA/GDMA. Important content includes GDMA request/queue/event enums, device/resource/queue/context structs, doorbell/CQE/EQE/WQE HW layouts, DMA/MR/PD protocol messages, capability flags, and queue/memory/request function prototypes. Dependencies are DMA, netdevice, PCI, workqueues, debugfs, xarray, and shared-memory bootstrap support; integration role is the transport/control plane used by MANA Ethernet/RDMA drivers to communicate with NIC firmware and manage queues. Risks/study notes: many structs are marked “HW DATA”, so field layout/bitfields are ABI-sensitive; several names/fields appear typo-prone (`doolbell_id`, `destory_pd`), so matching firmware protocol matters more than aesthetics; queue index semantics differ by queue type and owner bits are central to empty/full detection.
