# Research: sources/bpf-next/mm/util.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/util.c`
- Purpose: MM utility collection spanning memory/string duplication helpers, user-copy allocation helpers, mmap layout/randomization, overcommit accounting, folio/page helpers, mmap compatibility plumbing, and page snapshot/debug support.
- Important symbols: allocation helpers (`kstrdup`, `kmemdup_noprof`, `kvmemdup`, `memdup_user`, `strndup_user`, `memdup_user_nul`); layout/accounting helpers (`randomize_stack_top`, `randomize_page`, `arch_pick_mmap_layout`, `__account_locked_vm`, `vm_mmap*`, `__vm_enough_memory`); folio/page helpers (`folio_mapping`, `folio_copy`, `folio_mc_copy`, `flush_dcache_folio`, `snapshot_page`); compatibility mmap path (`compat_set_desc_from_vma`, `compat_vma_mmap`, `mmap_action_prepare`, `mmap_action_complete`).
- Configuration: many feature gates shape behavior, especially `CONFIG_ARCH_WANT_DEFAULT_TOPDOWN_MMAP_LAYOUT`, `CONFIG_SYSCTL`, `CONFIG_MMU`, `CONFIG_ARCH_HAS_USER_SHADOW_STACK`, sparsemem options, and optional PFN/folio arch hooks.
- Dependencies/integration: ties into slab/vmalloc, uaccess, sysctl, security hooks, fsnotify, KUnit export control, userfaultfd unmap completion, and driver mmap transition infrastructure via `vm_area_desc` and `mmap_action`.
- Risks: this is a mixed-responsibility file, so side effects are easy to miss. Overcommit behavior is global and sysctl-driven; `vm_mmap*()` also handles userfaultfd unmap notifications and population; the compat mmap helpers exist specifically because stacked `.mmap()` callers must interoperate with newer `.mmap_prepare()` logic without rebuilding VMA creation from scratch.
- Study notes: treat it as a toolbox, not a cohesive subsystem. For ABI-sensitive behavior, focus on `vm_mmap*`, overcommit/accounting, and the compat mmap bridge.
