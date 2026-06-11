# Research: sources/bpf-next/mm/swapfile.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swapfile.c`
- Purpose: central swap-device manager covering swapon/swapoff, swap extent mapping, per-cluster allocation/free/reclaim, swap-count accounting, and swap-device lifetime/refcounting.
- Core state: global `swap_info[]`, `swap_active_head`, `swap_avail_head`, `nr_swap_pages`, `total_swap_pages`, and per-CPU `percpu_swap_cluster` caches drive allocation; `swap_lock` protects global device state, while each `swap_cluster_info` has its own lock and list membership flag.
- Allocation engine: clusters move across `FREE`, `NONFULL`, `FRAG`, `FULL`, and `DISCARD`; `cluster_alloc_swap_entry()`, `swap_alloc_fast()`, and `swap_alloc_slow()` place folios or hibernation slots; `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, and `folio_free_swap()` are the high-level folio-facing APIs.
- Swap-table/count handling: `__swap_cluster_free_entries()`, `swap_put_entries_cluster()`, and `swap_dup_entries_cluster()` update the encoded count plus optional `extend_table` overflow state; reclaim helpers opportunistically drop clean swapcache when counts hit zero.
- Activation/lifetime: `swapon` parses the header, builds extents, sets up cluster tables and swap cgroup/zeromap state, decides SSD/discard flags, then `enable_swap_info()` resurrects `percpu_ref` users and exposes the device; `swapoff` removes the device from allocation, forces `try_to_unuse()`, kills refs, flushes work/percpu caches, and frees all metadata.
- Integration role: this file is the backend for the interfaces declared in `swap.h`; `swap_state.c` depends on its device refs, count rules, and cluster tables, while memcg/zswap/hibernation/procfs all hook in here.
- Risks/study notes: lock ordering and lifetime rules are the hardest part of this subset; `SWP_WRITEOK`, `SWAP_USAGE_OFFLIST_BIT`, RCU, and `percpu_ref` jointly prevent swapoff races; reclaim paths intentionally drop cluster locks and must revalidate usability; discard and full-cluster reclaim add asynchronous state transitions that are easy to misread.
