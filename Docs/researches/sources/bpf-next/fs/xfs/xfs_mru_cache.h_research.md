# Research: sources/bpf-next/fs/xfs/xfs_mru_cache.h

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_mru_cache.h`
Purpose: public API for the MRU cache helper.

Important symbols/configuration:
- `struct xfs_mru_cache_elem` is the client-embedded node (`list_node`, `key`).
- `xfs_mru_cache_free_func_t` is the element destructor callback.
- Declares cache lifecycle and CRUD/lookup APIs.

Dependencies/integration:
- Consumers embed `xfs_mru_cache_elem` inside their own objects and register a free callback.

Risks:
- API shape exposes the lock-carrying `lookup` / `done` discipline implicitly; misuse can deadlock or sleep under spinlock.
- Elements must not be inserted multiple times with the same embedded node.

Study notes:
- Small header, but the ownership contract is important: removal returns the element without freeing; delete frees via callback.
