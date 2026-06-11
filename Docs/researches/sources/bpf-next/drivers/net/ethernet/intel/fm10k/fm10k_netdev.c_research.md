# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_netdev.c

Source group: `group-002484-54edfbd4f617`
Grouped report: `Docs/researches/groups/group-002484-54edfbd4f617_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_netdev.c`
- Purpose: netdevice-facing resource management and policy layer: queue memory allocation/freeing, `ndo_*` operations, VLAN/MAC sync, tunnel port sync, stats export, traffic-class reconfiguration, and macvlan destination-filter offload plumbing.
- Important symbols/configuration: resource lifecycle is `fm10k_setup_*_resources` / `fm10k_free_*_resources`; `fm10k_open`/`fm10k_close` bind queue resources and IRQs to runtime state; `fm10k_xmit_frame` handles VLAN-in-frame normalization and minimum packet padding before delegating to `fm10k_xmit_frame_ring`; `fm10k_set_rx_mode`, `fm10k_update_vid`, `fm10k_queue_{mac,vlan}_request`, and `fm10k_restore/reset_rx_state` stage control-plane updates through mailbox-backed work queues.
- Dependencies: uses Linux netdev, VLAN, multicast/unicast sync, UDP tunnel NIC APIs, macvlan acceleration hooks, and driver mailbox/hardware ops exposed through `struct fm10k_hw` and `struct fm10k_intfc`.
- Integration role: this is the bridge between kernel netdevice semantics and the lower-level ring/PCI/mailbox code; it translates user-visible operations into queued switch-manager or host mailbox updates and queueing-scheme resets.
- Risks and study notes: many netdev operations intentionally queue control work instead of touching hardware directly, so behavior is asynchronous; VLAN handling mixes default VID, override state, and per-ring `vid` flags; macvlan offload is tightly constrained by available GLORT space and destination-filter-only hardware behavior.
