# Research: sources/bpf-next/drivers/scsi/libfc/fc_npiv.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_npiv.c`
- Purpose: small NPIV/VN_Port helper layer for creating and tracking virtual ports under a parent N_Port.
- Important symbols/config:
  - `libfc_vport_create()` allocates a new `fc_lport` for a `fc_vport`, links it into the parent’s `vports` list, and stores backpointer in `vport->dd_data`.
  - `fc_vport_id_lookup()` resolves a fabric ID to either the parent N_Port or one of its VN_Ports.
  - `enum libfc_lport_mutex_class` marks nested VN_Port locking for lockdep.
- Dependencies/integration:
  - Relies on parent `fc_lport` mutex and list management from the lport layer.
  - Uses `__fc_linkup()` / `__fc_linkdown()` from lport state handling to mirror parent link/state into vports.
- Integration role:
  - Bridges fabric-level N_Port events to child NPIV virtual ports via `fc_vport_setlink()` and `fc_vports_linkchange()`.
- Risks:
  - Correctness depends on taking parent and child `lp_mutex` in the documented nested order.
  - State propagation is shallow by design; VN_Port behavior is largely delegated back into normal lport code.
- Study notes:
  - Read alongside `fc_lport_enter_ready()` / `fc_lport_enter_reset()` to understand when NPIV children get activated or forced linkdown.
