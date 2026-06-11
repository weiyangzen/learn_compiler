# Research: sources/bpf-next/net/bridge/br_mrp_netlink.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_mrp_netlink.c`
Purpose: netlink parser/serializer for bridge MRP configuration and status.

- Defines `nla_policy` tables for top-level `IFLA_BRIDGE_MRP_*` attributes and each nested object: instance, port state/role, ring state/role, test start, interconnect role/state, and interconnect test start.
- Parse helpers like `br_mrp_instance_parse`, `br_mrp_port_state_parse`, `br_mrp_ring_role_parse`, `br_mrp_start_test_parse`, and `br_mrp_in_role_parse` validate required fields, unpack typed attributes, and forward to the operational API in [br_mrp.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp.c).
- `br_mrp_parse` is the main dispatcher. It also blocks MRP enablement when classic STP is active (`br->stp_enabled != BR_NO_STP`) and fixes up `br` from `p->br` for per-port requests.
- `br_mrp_fill_info` serializes active MRP instances back into nested `IFLA_BRIDGE_MRP_INFO*` attributes, including port ifindexes, ring/interconnect roles and states, and current test parameters.
- `br_mrp_ring_port_open` and `br_mrp_in_port_open` expose runtime loss-of-continuity state by toggling `BR_MRP_LOST_CONT` / `BR_MRP_LOST_IN_CONT` on bridge ports and emitting link-info notifications.
- Risks/study notes: validation is attribute-centric and direct; the file assumes callers already selected the correct bridge/port object; error text is carried through `extack`, so attribute naming and required-field coverage are part of the ABI.
