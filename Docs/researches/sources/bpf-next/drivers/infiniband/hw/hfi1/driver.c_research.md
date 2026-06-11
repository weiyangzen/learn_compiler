# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/driver.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/driver.c`
- Purpose: core runtime logic for receive processing, capability parameter handling, link-state transitions, MTU/LED/reset management, and packet dispatch for normal and IPoIB traffic.
- Important symbols/config: module params `max_mtu`, `cu`, `cap_mask`; capability parsing in `hfi1_caps_set/get()`; receive-path helpers (`init_packet()`, `process_rcv_packet*()`, `handle_receive_interrupt*()`); ECN handling via `hfi1_process_ecn_slowpath()` and prescan logic; packet-type dispatch tables `normal_rhf_rcv_functions` and `netdev_rhf_rcv_functions`; admin helpers like `set_mtu()`, `hfi1_reset_device()`, LED override timers.
- Dependencies: broadest dependency surface in this subset: Linux PCI/interrupt/net/timer APIs, RDMA core (`rvt_qp`, `ib_header`, opcodes), `common.h` RHF helpers, debug/fault hooks, and many helpers/types from `hfi.h`, `qp.h`, `sdma.h`, `ipoib.h`, `netdev.h`.
- Integration role: this is the receive datapath and significant control-plane glue. It interprets RHFs from hardware, maps them to packet handlers, cooperates with QP state machines, updates header queue heads back to hardware, and handles transitional link behavior.
- Risks: the fast path intentionally trusts hardware-derived `packet->etype` as an array index. Prescan mutates queued packet headers in place to clear FECN/BECN. There is substantial concurrency around QP lookup, per-context state, and link-state workqueues. Packet parsing spans 9B and 16B wire formats, so header-length/accounting errors are high impact.
- Study notes: read in this order: module capability policy, `init_packet()`/RHF helpers, `handle_receive_interrupt*()`, then the type-specific handlers (`process_receive_ib`, `process_receive_bypass`, KDETH paths). The dispatch tables at the end are the map of receive semantics.
