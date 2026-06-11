# Research: sources/bpf-next/net/xfrm/xfrm_policy.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_policy.c`
- Purpose: core SPD implementation for XFRM/IPsec policies. It owns policy allocation/destruction, selector matching, hash/tree indexing, socket policy support, outbound bundle creation, inbound policy verification, per-net init/teardown, and optional migration/audit plumbing.
- Important symbols:
  `xfrm_selector_match()` does AF-specific selector matching.
  `xfrm_policy_insert()/xfrm_policy_delete()/xfrm_policy_flush()` manage SPD contents.
  `xfrm_policy_lookup_bytype()/xfrm_policy_lookup()` are the main policy search paths.
  `xfrm_lookup_with_ifid()` is the outbound entrypoint that resolves policy, states, and bundles.
  `__xfrm_policy_check()` is the inbound/forward enforcement path against secpath and templates.
- Data structures/configuration: exact-policy hashes use `policy_bydst` and `policy_byidx`; inexact selectors use `xfrm_pol_inexact_bin` plus RB trees of `xfrm_pol_inexact_node`, keyed by `(net,type,family,dir,if_id)` in `xfrm_policy_inexact_table`. Ordering is by `priority`, then `pos` to preserve historical first-match behavior. Config gates materially change behavior: `CONFIG_XFRM_SUB_POLICY`, `CONFIG_XFRM_MIGRATE`, `CONFIG_XFRM_STATISTICS`, `CONFIG_XFRM_ESPINTCP`, IPv6/MIP6.
- Dependencies/integration: heavily coupled to `net->xfrm` per-net state, `xfrm_state_find()` / `xfrm_state_sort()` / `xfrm_state_mtu()`, AF hooks via `xfrm_policy_afinfo`, security hooks (`security_xfrm_*`), route/dst APIs, netfilter session decoding, device offload (`XFRM_DEV_OFFLOAD_PACKET`), KM notifications (`km_policy_expired`, `km_migrate`), and `xfrm_hash.h` hashing helpers.
- Integration role: this file is the bridge between abstract policy and actual packet handling. Outbound it turns flows into `xfrm_dst` bundles or dummy/queued routes; inbound it checks decoded flow metadata against policies and secpath/template requirements. It also exposes registration points (`xfrm_policy_register_afinfo`, `xfrm_if_register_cb`) used by AF-specific and interface-specific code.
- Risks: concurrency is intricate: RCU, seqcounts, timers, workqueues, and per-policy locks all interact. The inexact-tree merge/reinsert logic is correctness-sensitive. Packet-offload policies/states are intentionally list-head biased, so ordering bugs can silently change lookup results. Bundle lifetime/refcount handling and queue fallback (`DST_XFRM_QUEUE`) are also easy places for leaks or stale-route bugs.
- Study notes: trace three paths first: `xfrm_policy_insert()` for SPD population, `xfrm_lookup_with_ifid()` for outbound use, and `__xfrm_policy_check()` for inbound enforcement. The inexact policy tree comment near the top is the key mental model for non-exact selector lookups.
