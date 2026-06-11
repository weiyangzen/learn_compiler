# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.c`
- Purpose: `dm_space_map` implementation for general disk metadata, backed by `ll_disk` and transaction-safe old/current views.
- Important symbols/configuration: `struct sm_disk`, ops table methods (`extend`, `get_nr_free`, `set_count`, `inc_blocks`, `new_block`, `commit`, `copy_root`), and constructors `dm_sm_disk_create/open`.
- Dependencies: low-level ll space-map functions from `dm-space-map-common.c`, transaction manager, and exported `dm_space_map` interface.
- Integration role: wraps low-level bitmap/refcount machinery behind the generic `dm_space_map` vtable used by higher layers.
- Risks: free-space accounting is intentionally conservative: `get_nr_free()` subtracts allocations made in the current transaction because rollback safety forbids reusing blocks from the previous committed view. `new_block()` scans in two ranges to avoid starvation around `begin`.
- Study notes: `old_ll` snapshots the committed state; `ll` is current transactional state. `sm_disk_commit()` copies `ll` into `old_ll` after flushing changes.
