# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.c

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.c`
- Purpose: implements bridge offloads for ICE switchdev mode: bridge membership, VLAN bookkeeping, FDB learning/offload, and periodic ageing.
- Important symbols/config:
  - `ice_fdb_ht_params` defines the rhashtable keying on `(MAC, VID)`.
  - `ice_eswitch_br_flow_create()` builds two hardware rules per FDB entry: a forwarding rule and a guard rule.
  - `ice_eswitch_br_switchdev_event()` and `ice_eswitch_br_event_blocking()` connect switchdev notifier events to asynchronous work and blocking VLAN/bridge operations.
  - `ice_eswitch_br_update_work()` ages non-user FDB entries every second.
- Dependencies: bridge/switchdev notifiers, xarray, rhashtable, workqueues, ICE advanced switch rule APIs, VLAN/VSI helpers, representor helpers, and tracing.
- Integration role:
  - Maintains one software bridge model per eswitch (`ice_esw_br_offloads->bridge`).
  - Maps bridge events into ICE hardware filters and keeps per-port VLAN/FDB state.
  - Handles both uplink ports and representor ports, including LAG uplink discovery.
- Risks:
  - Only one bridge is supported per eswitch; attempts to span multiple bridges return `-EOPNOTSUPP`.
  - VLAN handling has special semantics: VLAN 1 is treated as the “untagged” control case, and PVID+UNTAGGED are only supported together.
  - Adding a PVID flushes existing port VLANs/FDB implications, so reconfiguration is disruptive.
  - Much of the work is deferred to a workqueue and later synchronized with RTNL; ordering bugs would surface here first.
  - Ageing only removes dynamically learned entries; user-added entries are preserved.
- Study notes: follow the lifecycle `bridge create/get -> port link -> VLAN add -> FDB add -> flow install -> ageing/delete`. The guard rule is important: it constrains traffic so forwarded packets do not bypass source checks.
