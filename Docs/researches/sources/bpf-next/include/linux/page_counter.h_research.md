# Research: sources/bpf-next/include/linux/page_counter.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_counter.h`
- Hierarchical page accounting structure for memcg-like controllers.
- Important symbols/config: `struct page_counter` fields for usage, watermarks, min/low/high/max protection, parent linkage, and fail counting; APIs for charge/uncharge/try-charge and limit/protection updates. `PAGE_COUNTER_MAX` depends on word size and `PAGE_SIZE`.
- Dependencies/integration: used by memory-control subsystems; integrates atomics, cacheline padding, and optional protection calculations under `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM`.
- Risks/study notes: comments show which fields are hot and cacheline-isolated; performance-sensitive code relies on that layout. `page_counter_set_high()` is just `WRITE_ONCE`, while `set_max()` is a full function, so limit types have different update semantics.
