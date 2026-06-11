# Research: sources/bpf-next/include/net/garp.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/garp.h`
- Purpose: Generic Attribute Registration Protocol declarations for bridge/STP-adjacent registration applications like GVRP.
- Important symbols: wire-format headers (`garp_pdu_hdr`, `garp_msg_hdr`, `garp_attr_hdr`), applicant state/event/action enums, and runtime objects (`garp_application`, `garp_applicant`, `garp_port`).
- Dependencies/integration: tied to `stp_proto`, `net_device`, timers, skb queues, and RCU; applications register themselves via `garp_register_application()`.
- Risks/study notes: skb control-block reuse via `garp_cb()` depends on `BUILD_BUG_ON` size safety; per-port applicant pointers are RCU-managed, so teardown ordering matters.
