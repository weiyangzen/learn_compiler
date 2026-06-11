# Research: sources/bpf-next/net/netfilter/xt_recent.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_recent.c`
- Purpose: stateful `recent` match tracking recently seen IPs, hit timestamps, optional TTL matching, per-netns named tables, and `/proc/net/xt_recent/*` management.
- Key symbols: `recent_table` owns per-name state; `recent_entry` stores masked address, TTL, and a ring of timestamps; `recent_mt()` implements `SET`, `REMOVE`, `CHECK`, `UPDATE`, `REAP`; procfs handlers expose and mutate tables.
- Dependencies/integration: uses pernet ops, procfs, jhash-based bucket lookup, global `recent_lock`/`recent_mutex`, and IPv4/IPv6 address extraction with optional mask application via `nf_inet_addr_mask()`.
- Risks/study notes: this is another heavily stateful file. Watch the validation rules in `recent_mt_check()`: exactly one base operation bit must be set, `REAP` requires `seconds`, `hit_count` is capped, and rev0 is converted to rev1 with an all-ones default mask for compatibility. TTL handling changes for forwarded packets by incrementing TTL/hop-limit in some cases.
