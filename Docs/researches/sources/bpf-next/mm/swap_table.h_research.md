# Research: sources/bpf-next/mm/swap_table.h

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swap_table.h`
- Purpose: defines the encoded representation of a swap slot’s state inside per-cluster swap tables and the accessor helpers around that encoding.
- Encoding model: one atomic-long entry per swap slot, representing `NULL` (free), `shadow` (swapped out, optionally carrying workingset/memcg info), `PFN` (cached folio), reserved pointer form, or `SWP_TB_BAD`; top bits carry `SWAP_COUNT`.
- Important symbols: `SWAP_CACHE_PFN_BITS`, `SWP_TB_COUNT_BITS`, `SWP_TB_COUNT_MASK`, `SWP_TB_BAD`, and `SWAP_COUNT_SHIFT` determine the bit layout; `pfn_to_swp_tb()`, `shadow_to_swp_tb()`, `swp_tb_to_folio()`, `swp_tb_to_shadow()`, and `swp_tb_get_count()` are the main conversion helpers.
- Locking/accessors: `__swap_table_set()/xchg()/get()` require the cluster lock (or equivalent checked context); `swap_table_get()` is the RCU read-side accessor for lockless lookup paths.
- Integration role: this is the central wire format shared by `swap_state.c` and `swapfile.c`; swap-count semantics, cache presence tests, and bad-slot marking all depend on these helpers.
- Risks/study notes: the bit budget is architecture-dependent and guarded by `BUILD_BUG_ON`; shadow encoding deliberately reuses XArray value format; overflowed swap counts rely on external `extend_table` storage in `swapfile.c`, so `SWP_TB_COUNT_MAX` is not the real hard ceiling.
