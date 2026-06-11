# Research: sources/bpf-next/mm/memfd_luo.c

Source group: `group-004006-b68de7ade546`
Grouped report: `Docs/researches/groups/group-004006-b68de7ade546_research.md`

## `sources/bpf-next/mm/memfd_luo.c`
- Purpose: adds Live Update Orchestrator preservation/retrieval for shmem-backed memfd across kexec. It serializes file metadata plus pinned folio locations, preserves backing memory via KHO/LUO APIs, and reconstructs a memfd in the next kernel.
- Important symbols/configuration:
  - Preserve path: `memfd_luo_preserve()`, `memfd_luo_preserve_folios()`, `memfd_luo_freeze()`, `memfd_luo_unpreserve()`.
  - Retrieve path: `memfd_luo_retrieve()`, `memfd_luo_retrieve_folios()`, `memfd_luo_finish()`, `memfd_luo_discard_folios()`.
  - Registration: `memfd_luo_file_ops`, `memfd_luo_handler`, `memfd_luo_init()` via `late_initcall`.
  - Matching/filtering: `memfd_luo_can_preserve()` only accepts anonymous shmem files (`shmem_file(file) && !inode->i_nlink`), excluding hugetlb memfd in practice.
- Dependencies/integration:
  - Depends on liveupdate/KHO preservation APIs (`kho_preserve_folio`, `kho_preserve_vmalloc`, `kho_restore_folio`, etc.), shmem freeze/accounting/page-cache insertion helpers, `memfd_pin_folios()`, and memcg charging on restore via `mem_cgroup_charge()`.
  - Integrates as a `liveupdate_file_handler`, keyed by inode address from `memfd_luo_get_id()`.
- Risks:
  - The code intentionally allocates/pins folios for holes, so sparse memfds may expand during preservation and consume unexpected memory.
  - Restore is multi-step and partially destructive; errors after some folios are inserted leave cleanup to normal file lifetime for already-added folios.
  - The module comment says seals are not preserved, but the implementation serializes `ser->seals` and reapplies them in `memfd_luo_retrieve()`. That visible code/doc mismatch is a review hotspot.
  - Dirtying all preserved folios avoids data loss after restore but makes previously clean folios less reclaim-friendly.
- Study notes:
  - The preserve/retrieve pairing is straightforward: serialize `struct memfd_luo_ser`, preserve folios by PFN, then recreate a new memfd and repopulate shmem page cache.
  - The shmem-only restriction is enforced by `memfd_luo_can_preserve()`, not just the top-of-file documentation.
  - `memfd_luo_retrieve_folios()` is the key place where restored physical folios are reattached to normal MM state.
