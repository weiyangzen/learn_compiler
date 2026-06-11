# Research: sources/bpf-next/mm/cma_sysfs.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/cma_sysfs.c`
- Purpose: sysfs exposure of per-CMA-area allocation statistics and capacity.
- Important symbols: atomic accounting helpers `cma_sysfs_account_success_pages()`, `...fail_pages()`, `...release_pages()`; sysfs attributes `alloc_pages_success`, `alloc_pages_fail`, `release_pages_success`, `total_pages`, `available_pages`; init path `cma_sysfs_init()`.
- Dependencies: `struct cma_kobject` and `struct cma` sysfs fields from `cma.h`, global `mm_kobj`, standard kobject lifecycle.
- Integration role: creates `mm/cma/<area-name>/...` style metrics so runtime CMA behavior can be observed without debugfs.
- Risks: init error unwinds already-created kobjects, but per-area stats are only as accurate as call sites in CMA core; no locking around `available_count` reads, so visibility is snapshot-style rather than strongly synchronized.
- Study notes: release path frees the dynamically allocated `cma_kobject` via `cma_kobj_release()`, not directly in init failure branches.
