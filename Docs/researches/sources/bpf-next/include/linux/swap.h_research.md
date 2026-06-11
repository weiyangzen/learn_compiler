# Research: sources/bpf-next/include/linux/swap.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swap.h`
- Purpose: central swap/MM header defining swap flags, swap-area metadata, reclaim helpers, swapfile layout, and many public VM/swap entry points.
- Important symbols/config: swap activation flags (`SWAP_FLAG_*`), special swap-type reservations (`SWP_DEVICE_*`, `SWP_MIGRATION_*`, `SWP_HWPOISON`, `SWP_PTE_MARKER`), `union swap_header`, `reclaim_state`, `swap_extent`, and the large `swap_info_struct` state container. Behavior is heavily conditional on `CONFIG_SWAP`, `CONFIG_MEMCG`, `CONFIG_MIGRATION`, `CONFIG_DEVICE_PRIVATE`, etc.
- Dependencies/integration: deeply tied to MM, memcg, block, folio, and NUMA code. Exposes helpers for LRU operations, reclaim, swap accounting, swap device references, and swapfile activation to many MM subsystems.
- Risks/study notes: this header mixes stable conceptual API with many internal implementation details; many fields are concurrency-sensitive and guarded by documented lock ordering (`swap_lock` before `swap_info_struct.lock`). Special swap-type numbering and `MAX_SWAPFILES` calculations are ABI-critical because they determine encoding space used by PTE/swap entries.
