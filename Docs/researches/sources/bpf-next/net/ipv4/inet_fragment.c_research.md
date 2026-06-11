# Research: sources/bpf-next/net/ipv4/inet_fragment.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inet_fragment.c`
- Purpose: generic fragment-queue infrastructure shared by IPv4/IPv6 reassembly users, including queue storage, hashing, timers, destruction, and reassembly helpers.
- Important symbols: `struct ipfrag_skb_cb` stores fragment-run metadata in `skb->cb`; `fragrun_create()` / `fragrun_append_to_last()` build rb-tree “runs” of adjacent fragments; `ip_frag_ecn_table` encodes RFC 3168 ECN merge/drop outcomes.
- Queue lifecycle: `inet_frags_init()` / `inet_frags_fini()` manage slab lifetime; `fqdir_init()`, `fqdir_pre_exit()`, and `fqdir_exit()` manage per-net fragment directories and asynchronous teardown; `inet_frag_find()` looks up or creates queues through `rhashtable`.
- Reassembly helpers: `inet_frag_queue_insert()` enforces duplicate/overlap rules, `inet_frag_reasm_prepare()` normalizes the chosen head skb, and `inet_frag_reasm_finish()` walks the rb-tree/runs to build the final frag_list or coalesce payload.
- Dependencies and integration: depends on timers, workqueues, RCU, `rhashtable`, skb frag-list manipulation, generic fragment memory accounting, and protocol-specific constructor/destructor hooks supplied by callers.
- Risks and study notes: shutdown correctness depends on `fqdir->dead`, delayed free work, and `rcu_barrier()`; memory accounting is spread across queue-object size and skb `truesize`; overlap handling intentionally drops whole datagrams while duplicates are ignored.
