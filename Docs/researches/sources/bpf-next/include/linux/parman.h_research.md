# Research: sources/bpf-next/include/linux/parman.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/parman.h`
Purpose: API for a “linear priority array area” manager that maintains ordered items/priorities with backend resize/move callbacks. Important symbols are `struct parman_item`, `struct parman_prio`, `struct parman_ops`, `enum parman_algo_type`, and lifecycle functions (`parman_create()`, `parman_item_add()`, etc.). Dependency is just `list.h`; integration role is generic infrastructure for drivers needing ordered index assignment backed by hardware/programming moves. Risks/study notes: the header exposes only the abstract contract, so study should focus on callback semantics (`resize`, `move`) and how `base_count` / `resize_step` constrain backend capacity management.
