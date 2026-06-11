# Research: sources/bpf-next/net/bridge/br_mrp.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_mrp.c`
Purpose: software-side Media Redundancy Protocol (MRP) bridge support, including MRP instance lifecycle, test-frame generation/monitoring, frame classification, and ring/interconnect forwarding rules.

- Registers an `ETH_P_MRP` frame handler via `mrp_frame_type`; `br_mrp_process` routes MRP frames only for `BR_MRP_AWARE` ports.
- Instance management is handled by `br_mrp_add`, `br_mrp_del`, `br_mrp_port_del`, `br_mrp_find_*`, and `br_mrp_unique_ifindex`. Ports are assigned as primary, secondary, and optional interconnect ports and marked `BR_MRP_AWARE`.
- Software transmit path builds raw MRP frames with `br_mrp_skb_alloc`, `br_mrp_alloc_test_skb`, and `br_mrp_alloc_in_test_skb`. Periodic workqueues `br_mrp_test_work_expired` and `br_mrp_in_test_work_expired` generate ring and interconnect tests and detect loss conditions.
- Control operations include `br_mrp_set_port_state`, `br_mrp_set_port_role`, `br_mrp_set_ring_state`, `br_mrp_set_ring_role`, `br_mrp_start_test`, `br_mrp_set_in_state`, `br_mrp_set_in_role`, and `br_mrp_start_in_test`.
- Receive logic in `br_mrp_rcv` classifies ring vs interconnect frames and applies role/state-dependent forwarding or monitoring; helpers like `br_mrp_mrm_process`, `br_mrp_mra_process`, and `br_mrp_mim_process` update miss counters and trigger userspace-visible open/closed transitions.
- Integration role: extends the generic frame-type hook path from [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c), uses [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) for selective replication, and delegates hardware offload policy to [br_mrp_switchdev.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp_switchdev.c).
- Risks/study notes: forwarding policy is highly role-sensitive (`MRM`, `MRC`, `MRA`, `MIM`, `MIC`); teardown must cancel delayed work before clearing ports; many paths assume `rtnl_lock` or RCU; frame parsing is TLV-based and only partially consumed in-kernel, with non-test frames expected to be handled by userspace.
