# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mrp.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mrp.c`
- Purpose: Minimal MRP offload support for ring membership/role management using VCAP traps/redirects plus locked MAC entries for MRP test/control multicast addresses.
- Important symbols/config: fixed MRP DMACs, ring partner lookup by `mrp_ring_id`, VCAP cookies `OCELOT_VCAP_IS2_MRP_*`, trap key masks that ignore the last MAC byte to match both test/control classes.
- Dependencies/integration: uses switchdev MRP objects, VCAP filter add/del helpers, `ocelot_trap_add/del`, and MAC table learn/forget helpers.
- Behavior: adding an MRC role learns blackhole MACs, finds the partner ring port, installs a redirect rule for test frames, and traps MRP traffic to CPU; non-MRC with `sw_backup` only installs the trap.
- Risks/study notes: partner discovery assumes exactly one other port shares the same `mrp_ring_id`; MAC cleanup only occurs when no port in the switch still has a nonzero `mrp_ring_id`.
