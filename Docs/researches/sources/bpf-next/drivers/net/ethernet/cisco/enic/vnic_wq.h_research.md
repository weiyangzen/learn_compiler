# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.h`
Purpose: WQ MMIO layout, buffer metadata, DEVCMD2 controller structure, inline posting/doorbell/service helpers, and public API.
Important symbols/configuration: `struct vnic_wq_ctrl`, `struct vnic_wq_buf`, `struct devcmd2_controller`. Inline helpers expose avail/used counts, next descriptor, explicit `vnic_wq_doorbell()`, posting with `desc_skip_cnt`, and completion servicing until `completed_index`.
Dependencies/integration: used by ENIC TX paths and DEVCMD2 initialization.
Risks: `vnic_wq_post()` does not doorbell; callers must explicitly ring via `vnic_wq_doorbell()` or other higher-level logic. `desc_skip_cnt` supports multi-descriptor occupancy but completion servicing increments `desc_avail` one per traversed buffer.
Study notes: compared with RQ, WQ posting is caller-driven and more flexible, reflecting TX-side descriptor composition needs.
