# Research: sources/bpf-next/net/bridge/br_mrp_switchdev.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_mrp_switchdev.c`
Purpose: bridge-to-switchdev adapter for MRP offload, with fallback classification between full hardware offload, software backup, and unsupported.

- `br_mrp_switchdev_port_obj` is the core helper: it adds or deletes `switchdev_obj` instances on `br->dev` and maps results to `BR_MRP_HW`, `BR_MRP_SW`, or `BR_MRP_NONE`.
- Object-level wrappers cover MRP instance create/delete and role/state/test control: `br_mrp_switchdev_add`, `br_mrp_switchdev_del`, `br_mrp_switchdev_set_ring_role`, `br_mrp_switchdev_send_ring_test`, `br_mrp_switchdev_set_ring_state`, `br_mrp_switchdev_set_in_role`, `br_mrp_switchdev_send_in_test`, and `br_mrp_switchdev_set_in_state`.
- Port-level wrappers `br_mrp_port_switchdev_set_state` and `br_mrp_port_switchdev_set_role` map bridge MRP changes to switchdev attributes (`SWITCHDEV_ATTR_ID_PORT_STP_STATE`, `SWITCHDEV_ATTR_ID_MRP_PORT_ROLE`).
- Integration role: pure hardware-offload boundary used by [br_mrp.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp.c). If `CONFIG_NET_SWITCHDEV` is off, most operations return software fallback or no-op.
- Risks/study notes: offload semantics depend on drivers recognizing several `SWITCHDEV_OBJ_ID_*` and `SWITCHDEV_ATTR_ID_*` types; `br_mrp_switchdev_set_ring_role` and `br_mrp_switchdev_set_in_role` intentionally try a second `sw_backup` path when pure HW is unavailable, but the visible conditionals are asymmetric and worth reviewing carefully.
