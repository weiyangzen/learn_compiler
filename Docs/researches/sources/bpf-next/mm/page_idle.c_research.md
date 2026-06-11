# Research: sources/bpf-next/mm/page_idle.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_idle.c`
- **Purpose:** Implements user-visible idle page tracking via a sysfs binary bitmap at `mm_kobj/page_idle/bitmap`, letting userspace mark/query PFNs as idle.
- **Important symbols/config:** `page_idle_get_folio()` only accepts online, non-tail, LRU folios as "user memory"; `page_idle_clear_pte_refs_*()` walks reverse mappings and clears accessed/young bits; `page_idle_bitmap_read()` and `page_idle_bitmap_write()` operate in `u64` chunks and reject unaligned offsets/sizes with `-EINVAL`.
- **Dependencies:** Uses folio APIs, `rmap_walk()`, MMU notifier callbacks, THP-aware PTE/PMD handling, `pfn_to_online_page()`, and sysfs bin attributes via `__BIN_ATTR`.
- **Integration role:** Bridges per-page idle metadata (`folio_test_idle`, `folio_set_idle`) with live page-table referenced bits, so idle state reflects actual MMU activity rather than only folio flags.
- **Risks:** Deliberately ignores non-LRU/isolated/non-user pages; racing folio identity/LRU membership is handled by recheck after `folio_try_get()`, but visibility is still best-effort; read/write return lengths are computed from advanced `in/out` pointers, so partial tail chunks depend on chunk-boundary behavior.
- **Study notes:** The key design choice is "user page == safe to `rmap_walk()`", not "all mapped memory"; reclaim interaction is explicit, with `folio_set_young()` used after clearing PTE refs so reclaim still sees recent activity.
