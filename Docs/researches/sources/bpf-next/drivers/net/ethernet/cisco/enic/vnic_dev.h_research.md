# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_dev.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_dev.h`
Purpose: public vNIC device model, ring abstraction, command entry points, and compatibility accessors.
Important symbols/configuration: fallback `readq()/writeq()` for platforms lacking them; ring alignment constants (`VNIC_DESC_*`); `enum vnic_dev_intr_mode`; `struct vnic_dev_ring`; `struct vnic_dev` state including resources, notify/stats/fw DMA buffers, proxy state, interrupt coalescing conversion info, and DEVCMD2 controller.
Dependencies/integration: included nearly everywhere in the ENIC/vNIC stack.
Risks: structure layout is central ABI for in-tree users; changes ripple widely. `VNIC_DESC_MAX_COUNT` default interacts with ring-allocation helpers when count is zero.
Study notes: use this header to map how control-plane state is shared across queue, interrupt, and firmware-command subsystems.
