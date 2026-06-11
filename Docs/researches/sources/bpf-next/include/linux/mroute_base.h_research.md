# Research: sources/bpf-next/include/linux/mroute_base.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mroute_base.h`
- Shared multicast-routing core types for IPv4/IPv6: virtual interfaces, multicast forwarding cache (`mr_mfc`), notifier payloads, tables, common allocation/iteration helpers, and procfs iteration support.
- Important symbols: `struct vif_device`, `struct mr_mfc`, `struct mr_table`, `struct mr_table_ops`, notifier helpers `mr_call_*`, cache refcount helpers `mr_cache_hold()`/`mr_cache_put()`, and iterator helpers for `/proc`.
- Integration role: centralizes the common storage and notifier API so `mroute.h` and `mroute6.h` only add protocol-specific keys and control paths.
- Risks/study notes: concurrency is nontrivial: RCU, refcounts, spinlocks, timers, and notifier sequencing are all visible here. The unresolved/resolved union inside `mr_mfc` is a notable lifecycle split.
