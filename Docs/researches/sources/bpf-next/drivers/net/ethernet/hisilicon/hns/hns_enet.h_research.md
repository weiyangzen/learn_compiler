# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_enet.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_enet.h`
Declares the NIC-private state, ring-data wrapper used by NAPI/IRQ management, version-adaptation ops for descriptor handling, and shared entry points used by the rest of the driver. Important symbols are `enum hns_nic_state`, `struct hns_nic_ring_data`, `struct hns_nic_ops`, `struct hns_nic_priv`, and the `tx_ring_data` / `rx_ring_data` indexing macros. Dependencies are the generic HNAE abstractions and kernel timer/workqueue/networking types. Integration role: this header defines the software-side control plane that ties platform discovery, AE handles, per-ring polling, and service/reset machinery together. Study note: the state bits here are central for understanding reset/reinit/test scheduling in both `hns_enet.c` and `hns_ethtool.c`.
