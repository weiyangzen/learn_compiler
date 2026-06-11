# Research: sources/bpf-next/net/sched/cls_flow.c

Source group: `group-004130-8647ce0660a7`
Grouped report: `Docs/researches/groups/group-004130-8647ce0660a7_research.md`

## `sources/bpf-next/net/sched/cls_flow.c`
- Purpose: generic flow classifier that derives one or more packet keys, then maps them to a classid by hashing or arithmetic transforms, with optional ematch prefiltering and tc actions.
- Important symbols: `flow_filter` stores key-selection and mapping parameters (`keymask`, `mode`, `mask`, `xor`, `rshift`, `addend`, `divisor`, `baseclass`, `hashrnd`, perturb timer); runtime path is `flow_classify()`; periodic re-seeding is `flow_perturbation()`; configuration path is `flow_change()`.
- Configuration/details: optional conntrack-derived keys are compiled behind `CONFIG_NF_CONNTRACK`; route classid behind `CONFIG_IP_ROUTE_CLASSID`; `FLOW_KEYS_NEEDED` controls when `skb_flow_dissect_flow_keys()` runs; perturbation timer is only meaningful in `FLOW_MODE_HASH`.
- Dependencies: uses flow dissector, skb/socket/dst metadata, optional conntrack tuple access, ematch engine, tc actions, and `tcf_block_netif_keep_dst()` because some key extraction depends on preserved dst state.
- Integration role: classifier kind `"flow"` providing a metadata/key-based class mapping stage for qdisc hierarchies; it plugs into cls API with ordinary list-based filter storage.
- Risks: key availability is partial and falls back to pointer folding in several helpers, so classification may depend on object identity rather than protocol fields; non-init-user-namespace callers cannot use `FLOW_KEY_SKUID/SKGID`; configuration validation is easy to misread because map mode only allows one key while hash mode allows many.
- Study notes: start with `flow_key_get()` and `flow_classify()`, then read `flow_change()` to understand which netlink attributes populate the mapping formula. The arithmetic transform path is simple; the interesting edge cases come from fallback key sources and hash perturbation.
