# Research: sources/bpf-next/include/net/act_api.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/act_api.h`
- Purpose: public kernel traffic-control action API for classifiers/qdiscs, covering action objects, ops tables, per-net IDR storage, stats, execution, dump/init, and hardware offload integration.
- Important symbols: `struct tcf_idrinfo`, `struct tc_action`, `struct tc_action_ops`, action flag macros (`TCA_ACT_FLAGS_*`), helper/stat functions (`tcf_lastuse_update`, `tc_act_hw_stats`, `tcf_action_exec`, `tcf_action_init`, `tcf_action_update_stats`, etc.).
- Configuration gate: most implementation-facing APIs exist only under `CONFIG_NET_CLS_ACT`; otherwise many helpers collapse away.
- Integration role: core contract for action modules like police/mirred/sample/etc. The ops table spans software execution, netlink init/dump, per-net setup, stats, offload translation, and device/psample extraction.
- Risks: concurrency is mixed: refcounts, atomics, per-cpu stats, spinlocks, RCU pointers, and per-net IDRs all coexist. Action modules must obey binding/reference semantics and offload flags carefully.
- Study notes: the `tc_action` common struct is shared state embedded/used by many action kinds; understanding `tcfa_refcnt`, `tcfa_bindcnt`, and stats update paths is key when reviewing action lifetime bugs.
