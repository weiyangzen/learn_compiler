# Research: sources/bpf-next/include/net/flow_offload.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/flow_offload.h`
- Purpose: TC/driver offload contract for match extraction, action representation, stats, and flow-block callback plumbing.
- Important symbols: typed `flow_match_*` wrappers expose key/mask pairs; `enum flow_action_id` and `struct flow_action_entry` define the offload action ABI; `struct flow_rule` packages a dissector-based match plus variable-length action list.
- Dependencies/integration: builds directly on `flow_dissector.h`; uses netlink extack heavily for driver capability rejection; flow-block types (`flow_block_cb`, `flow_block_offload`) connect qdiscs/devices to `tc_setup` callbacks.
- Risks/study notes: `flow_action_entry` is a large tagged union with driver-owned destructor hooks and cookies, so lifetime bugs are a real risk; stats validation helpers enforce uniform HW-stats mode across multi-action rules, which drivers must honor.
