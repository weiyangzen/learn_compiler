# Research: sources/bpf-next/net/bridge/br_private_mrp.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private_mrp.h`
- Purpose: private MRP state, switchdev integration API, and protocol header definitions for bridge MRP support.
- Important symbols/config: `struct br_mrp`, `enum br_mrp_hw_support`, `br_mrp_*` core APIs, `br_mrp_switchdev_*` APIs, and packed protocol headers such as `br_mrp_common_hdr`, `br_mrp_ring_test_hdr`, and `br_mrp_in_test_hdr`.
- Dependencies/integration/risk notes: bound to `uapi/linux/mrp_bridge.h` and surfaced in `br_netlink.c` via `br_mrp_parse()` / `br_mrp_fill_info()`. The explicit `NONE/SW/HW` offload model signals split control between software and hardware; that boundary is the key place to study when debugging state divergence.
