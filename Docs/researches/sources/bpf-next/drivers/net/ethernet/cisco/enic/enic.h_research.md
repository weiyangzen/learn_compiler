# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic.h

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic.h`
- Purpose: central ENIC private header defining device identity constants, queue/resource limits, private state, statistics structures, interrupt numbering, VF/port-profile state, and helper inlines.
- Important symbols/config: `struct enic` aggregates PCI device, vNIC config, mapped BARs, queues (`enic_wq`, `enic_rq`, `vnic_cq`, `vnic_intr`), NAPI array, RSS key, VXLAN offload state, SR-IOV/admin-channel metadata, work/timer objects, and locks (`devcmd_lock`, `enic_api_lock`); subsystem device IDs drive media reporting in ethtool.
- Dependencies: pulls in many hidden `vnic_*` headers plus `page_pool`; directly shared across `enic_main.c`, `enic_dev.c`, `enic_ethtool.c`, classifier code, and port-profile code.
- Integration role: this is the ENIC internal API surface; queue mapping helpers (`enic_cq_rq`, `enic_cq_wq`, `enic_msix_*`) encode how RX/TX queues, CQs, and interrupt vectors are related.
- Risks/study notes: the structure is large and cross-cutting; lifetime/locking of fields like `enable_count`, `enic_api_busy`, `pp`, and per-queue stats depends on conventions enforced in multiple C files rather than encapsulation.
