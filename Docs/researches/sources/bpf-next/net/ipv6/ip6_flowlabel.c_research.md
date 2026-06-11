# Research: sources/bpf-next/net/ipv6/ip6_flowlabel.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_flowlabel.c`
- Purpose: global IPv6 flow-label manager handling allocation, sharing policy, socket attachment, renewal/GC, and procfs visibility.
- Important symbols: global hash `fl_ht`, `fl_lookup()/fl_intern()`, `fl_create()`, `fl6_renew()`, `ipv6_flowlabel_get()/put()/renew()/opt()`, `fl6_merge_options()`, GC timer `ip6_fl_gc_timer`.
- Dependencies/config: uses per-net filtering only at lookup/purge time, socket-side linked lists under `ip6_sk_fl_lock`, RCU, procfs, and static key `ipv6_flowlabel_exclusive` for costly exclusive/optioned labels.
- Integration role: mediates `IPV6_FLOWLABEL_MGR`-style socket options, keeps flow-label ownership/share rules, and merges stored tx options with per-send options.
- Risks: flow labels are stored in a global table shared across netns with netns checks in traversal, so lifecycle reasoning spans global and per-net state; concurrency uses separate global and per-socket locks plus RCU; memory admission policy in `mem_check()` is heuristic and privilege-sensitive.
- Study notes: share modes materially affect ownership checks (`ANY`, `EXCL`, `PROCESS`, `USER`); exclusive or option-carrying labels toggle a static branch so the fast path can skip extra checks when unused.
