# Research: sources/bpf-next/net/ipv4/tcp_cong.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_cong.c`
- Purpose: common TCP congestion-control framework: registry, default/allowed algorithm management, per-socket assignment/reinit/cleanup, and built-in Reno helpers.
- Important symbols/config: global registry `tcp_cong_list` guarded by `tcp_cong_list_lock`; lookup functions `tcp_ca_find[_autoload|_key]`; lifecycle ops `tcp_register_congestion_control()`, `tcp_unregister_congestion_control()`, `tcp_update_congestion_control()`, `tcp_set_default_congestion_control()`, `tcp_set_congestion_control()`.
- Reno implementation: exports `tcp_slow_start()`, `tcp_cong_avoid_ai()`, `tcp_reno_cong_avoid()`, `tcp_reno_ssthresh()`, `tcp_reno_undo_cwnd()`, plus global `tcp_reno` ops. These are `__bpf_kfunc` and reused by other algorithms.
- Dependencies/integration: uses RCU for list readers, module refs via `bpf_try_module_get/bpf_module_put`, netns default pointer `net->ipv4.tcp_congestion_control`, ECN setup helpers, and tracepoint `trace_tcp_cong_state_set`.
- Risks: registry keys are name-hash based (`jhash` of fixed-size name field seeded by string length); update/remove correctness depends on RCU grace periods and caller-held refs. Policy paths distinguish restricted vs non-restricted algorithms.
- Study notes: this file is the anchor for every congestion-control module in this manifest. The other algorithms mostly provide `tcp_congestion_ops` implementations consumed here.
