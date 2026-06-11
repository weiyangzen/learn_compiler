# Research: sources/bpf-next/net/core/sock_destructor.h

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sock_destructor.h`
- Purpose: tiny helper header to classify whether an `skb` destructor represents socket write-memory accounting.
- Important symbols: `is_skb_wmem()` returns true for `sock_wfree`, `__sock_wfree`, and `tcp_wfree` when `CONFIG_INET` is enabled.
- Dependencies: depends on `net/tcp.h` for `tcp_wfree` and on destructor symbols defined in socket/TCP core.
- Integration role: gives other core code a single predicate for “TX-owned skb memory” without duplicating destructor comparisons.
- Risks: function-pointer classification is simple but brittle if new TX destructors are introduced and this helper is not updated.
- Study notes: read alongside `sock_wfree`/`__sock_wfree` in `sock.c` to understand what “wmem skb” means operationally.
