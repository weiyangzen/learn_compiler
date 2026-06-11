# Research: sources/bpf-next/drivers/net/team/team_mode_loadbalance.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_mode_loadbalance.c`
Purpose: load-balancing mode with programmable hash selection, optional hash-to-port mapping table, and per-hash/per-port TX byte statistics exposed as team options.

- Important symbols: `struct lb_priv`, `struct lb_priv_ex`, `struct lb_port_priv`, BPF program state `fp/orig_fprog`, selector functions (`lb_hash_select_tx_port`, `lb_htpm_select_tx_port`), mode options `bpf_hash_func`, `lb_tx_method`, `lb_tx_hash_to_port_mapping`, `lb_hash_stats`, `lb_port_stats`, `lb_stats_refresh_interval`.
- Dependencies: classic socket filter/BPF program creation (`bpf_prog_create`), per-CPU stats, delayed work for stats refresh, team option framework, and RCU for BPF/port mapping pointers.
- Integration role: registers mode kind `"loadbalance"` and extends core with programmable port selection plus monitoring surfaces userspace can poll via netlink.
- Risks: stats refresh walks all CPUs and all 256 hash buckets under RTNL-driven delayed work; BPF handling stores both compiled program and original filter blob and must synchronize destruction; mapping setters only accept currently TX-enabled ports, so topology changes can invalidate mappings.
- Study notes: the transmitted hash is only 8 bits, formed by XOR-folding the 32-bit BPF result; port removal calls `lb_tx_hash_to_port_mapping_null_port()` to clear stale mappings and trigger option-change events.
