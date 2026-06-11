# Research: sources/bpf-next/mm/kfence/kfence.h

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kfence/kfence.h`
- Purpose: internal KFENCE interface and metadata definitions shared by core, report, and tests.
- Important symbols/config: canary macros `KFENCE_CANARY_PATTERN_U8/U64`, `KFENCE_STACK_DEPTH`, `enum kfence_object_state`, `struct kfence_track`, `struct kfence_metadata`, `KFENCE_METADATA_SIZE`, `addr_to_metadata()`, error/fault enums.
- Dependencies: slab definitions from `../slab.h`, `struct seq_file`, RCU/list/spinlock types through kernel headers.
- Integration role: defines the canonical metadata layout that maps one object per guarded page pair and underpins reporting, debugfs, and fault lookup.
- Risks: `addr_to_metadata()` depends on exact pool layout `(PAGE_SIZE * 2)` stepping; any layout change must be synchronized with pool initialization logic. Comments describe invariants around `addr`.
- Study notes: useful anchor file before reading `core.c` and `report.c`; most runtime state names referenced there are declared here.
