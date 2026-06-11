# Research: sources/bpf-next/net/bridge/netfilter/ebt_limit.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_limit.c`
Purpose: rate-limit match for bridge frames using a token-bucket style credit system copied from older xtables limit logic.

Important symbols/configuration: global `limit_lock` serializes updates; `ebt_limit_mt()` replenishes `credit` based on elapsed `jiffies`; `user2credits()` converts user ABI units (`EBT_LIMIT_SCALE`) into internal credits; `ebt_limit_mt_check()` initializes runtime state and rejects overflow/bad burst.

Dependencies and integration: xtables bridge match `"limit"`; has `CONFIG_NETFILTER_XTABLES_COMPAT` struct for 32-bit compat layout.

Risks: per-rule mutable state lives in the match info itself and is protected by a single global lock, which is simple but contended; overflow handling is explicit and critical to prevent broken rate caps.

Study notes: userspace-visible fields are only `avg` and `burst`; the rest are kernel-maintained runtime state, which explains the `usersize` cutoff and compat struct.
