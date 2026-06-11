# Research: sources/bpf-next/net/hsr/hsr_framereg.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_framereg.c`
- Purpose: maintains node databases, self/proxy node handling, duplicate-discard sequence tracking, supervision-frame node merging, and prune timers.
- Important symbols: `hsr_get_node()`, `hsr_get_seq_block()`, `hsr_handle_sup_frame()`, `hsr_register_frame_in()`, `hsr_register_frame_out()`, `prp_register_frame_out()`, `hsr_prune_nodes()`, `hsr_prune_proxy_nodes()`, `hsr_get_node_data()`.
- Dependencies/integration: central to forwarding; uses xarrays for sparse sequence-number blocks, RCU lists for node DBs, and netlink notifications `hsr_nl_ringerror()` / `hsr_nl_nodedown()`.
- Risks/study notes: duplicate discard is intentionally biased toward false negatives rather than false positives. Sequence tracking is per-node and per-port-count, with block reuse in a fixed ring buffer. Supervision-frame merge logic can collapse node B identity into node A and merge sequence history, which is subtle and concurrency-sensitive.
