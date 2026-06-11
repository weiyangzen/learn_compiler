# Research: sources/bpf-next/net/mac80211/mesh_pathtbl.c

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh_pathtbl.c`
Purpose: mesh path table and fast-tx cache implementation. It owns allocation, hash-table/list indexing, expiry, gate bookkeeping, frame queue transfer, and cleanup for both direct mesh paths and MPP proxy paths.

- Important symbols:
  - `mesh_rht_params` and `fast_tx_rht_params` define rhashtable layouts for `struct mesh_path` and `struct ieee80211_mesh_fast_tx`.
  - `mesh_path_assign_nexthop()` updates the RCU next-hop pointer and rewrites queued frame headers in-place.
  - `prepare_for_gate()` and `mesh_path_move_to_queue()` retarget queued traffic through a gate, adding mesh address-extension fields when needed.
  - `mesh_path_add()`, `mpp_path_add()`, `mesh_path_del()`, `mesh_path_flush_by_nexthop()`, `mesh_path_flush_by_iface()` are the main lifecycle entrypoints.
  - Fast-xmit maintenance lives in `mesh_fast_tx_get()`, `mesh_fast_tx_cache()`, `mesh_fast_tx_gc()`, and flush helpers.
  - `mesh_plink_broken()` deactivates all routes using a failed peer and emits PERRs.
- Dependencies/configuration:
  - Uses Linux `rhashtable`, RCU lists, SKB queues, timers, and internal mac80211 fast-xmit/key abstractions.
  - Respects limits from `mesh.h`, especially queue sizes and max path count.
- Integration role:
  - Supplies shared storage and lookup primitives for HWMP and peer-link code.
  - Connects routing and forwarding: path activation immediately releases buffered frames via `mesh_path_tx_pending()`.
  - Gate support provides last-resort forwarding when direct discovery exhausts retries.
- Risks:
  - `mesh_path_fix_nexthop()` claims caller must hold `state_lock`, but it acquires that lock itself; that mismatch could cause confusion or deadlocks if used per comment.
  - `mesh_path_add()` increments `mpaths` before allocation/insert; error handling depends on later `mesh_path_free_rcu()` decrements during deletion, so this counter path is worth validating carefully in failures.
  - `prepare_for_gate()` expands SKBs with `skb_push()` and `memmove()`; callers must guarantee headroom.
  - `mesh_fast_tx_cache()` only supports selected ciphers and hardware-uploaded, untainted keys; fast path silently declines otherwise.
- Study notes:
  - The walk-list plus rhashtable dual indexing is central: hash for lookup, hlist for iteration/GC.
  - Gate logic is easier to understand by tracing `mesh_path_timer()` in `mesh_hwmp.c` into `mesh_path_send_to_gates()` here.
