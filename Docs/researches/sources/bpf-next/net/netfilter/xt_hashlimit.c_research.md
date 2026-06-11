# Research: sources/bpf-next/net/netfilter/xt_hashlimit.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_hashlimit.c`
- Purpose: per-key rate limiting match (`hashlimit`) with revisioned ABI, per-netns tables, `/proc` visibility, IPv4/IPv6 keying, packet-count or byte-count modes, and newer rate-match windowing.
- Key symbols: `xt_hashlimit_htable` stores config, proc entry, delayed GC work, and hash buckets of `dsthash_ent`; `hashlimit_mt_common()` is the runtime evaluator; `cfg_copy()` normalizes rev1/2/3 config into `hashlimit_cfg3`; `/proc` readers use `dl_seq_ops*`.
- Dependencies/integration: uses jhash, RCU, delayed work, procfs, pernet ops, xtables `usersize` ABI trimming, and packet tuple extraction through `hashlimit_init_dst()`. IPv6 support is conditional on `CONFIG_IP6_NF_IPTABLES`.
- Risks/study notes: this is the most stateful file in the set. Important edge cases include races on entry creation (`race` path), saturation/overflow checks in `user2credits*()`, and behavior differences between classic token-bucket limiting and rev3 `XT_HASHLIMIT_RATE_MATCH`. `/proc` show paths recalc live counters under locks, so they are introspection, not static snapshots.
