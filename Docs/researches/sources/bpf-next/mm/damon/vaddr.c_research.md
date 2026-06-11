# Research: sources/bpf-next/mm/damon/vaddr.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/vaddr.c`
- Purpose: registers `DAMON_OPS_VADDR` and `DAMON_OPS_FVADDR`, implements virtual-address monitoring, address-space region derivation, access sampling, filtering, madvise-based actions, and migration/stat walks.
- Important symbols/config: `__damon_va_three_regions()`, `damon_va_init()` / `damon_va_update()`, `damon_va_prepare_access_checks()`, `damon_va_check_accesses()`, `damon_va_apply_scheme()`, and the MM walk ops for young/mkold/migrate/stat handling.
- Dependencies: MM/VMA walkers, page table helpers, hugepage/THP code, MMU notifier hooks, madvise syscall support, and DAMON internals.
- Integration role: primary backend for per-process or fixed virtual-range monitoring; scheme application here uses VM-aware page table walks rather than physical folio scans.
- Risks: several paths use raw `scheme->last_applied` folio pointers without holding references; access-check caching relies on static locals; migration destination selection depends on weights summing nonzero and uses a weighted-interleave-like mapping from file offset/address.
- Study notes: understand this file by separating three concerns: region modeling (`three_regions`), access-bit sampling (`mkold`/`young` walkers), and action execution (`madvise`, migrate, stat).
