# Research: sources/bpf-next/arch/arm64/mm/mteswap.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/mteswap.c`
- Purpose: preserves MTE allocation tags across swap-out/swap-in by storing per-page tag blobs in an `xarray` keyed by swap entry value.
- Important symbols/config: `mte_pages`, `mte_allocate_tag_storage()`, `mte_save_tags()`, `mte_restore_tags()`, `mte_invalidate_tags*()`, `arch_prepare_to_swap()`, and `arch_swap_restore()`.
- Dependencies/integration: uses MTE helpers (`page_mte_tagged`, `mte_save_page_tags`, `try_page_mte_tagging`, `mte_restore_page_tags`) and swap metadata (`page_swap_entry`, `swp_entry_t`). It plugs into swap preparation/restore hooks for folios.
- Risks/study notes: storage lifetime is tied to swap entry keys, so invalidation paths matter to avoid leaks or stale tag restores. Restore is best-effort: if the destination page cannot be tagged, tags are silently not reapplied.
