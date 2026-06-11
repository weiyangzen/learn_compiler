# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/netdev.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/netdev.h`
- Purpose: declarations and small helpers for the shared HFI1 “netdev RX” abstraction used by IPoIB/netdevice acceleration.
- Important symbols:
  - `struct hfi1_netdev_rxq`: NAPI + backpointer to shared RX object + receive context.
  - `struct hfi1_netdev_rx`: owns the dummy netdev, RX queues, RMT index tracking, per-id `xarray` device table, and atomic enable/netdev reference counts.
  - `HFI1_MAX_NETDEV_CTXTS` and `NUM_NETDEV_MAP_ENTRIES` cap the receive-context side.
  - Inline helpers expose queue count, context lookup, and RMT index state.
  - API surface covers receive-queue lifecycle, queue enable/disable, shared object allocation, and xarray-backed data registration/lookup.
- Dependencies: `hfi.h`, Linux netdevice APIs, `xarray`.
- Integration role: shared infrastructure beneath HFI1 IPoIB devices. It abstracts a pool of RX contexts/NAPI instances and a lookup table keyed by QPN-like IDs.
- Risks: `enabled` and `netdevs` are separate counters with different semantics; callers need to pair init/destroy and enable/disable correctly.
- Study notes: the device table is explicitly described as being needed for IPoIB VLAN-style identification.
