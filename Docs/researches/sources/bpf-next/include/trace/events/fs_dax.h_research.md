# Research: sources/bpf-next/include/trace/events/fs_dax.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fs_dax.h`
- Purpose: DAX filesystem tracepoints for PMD/PTE faults, zero-hole handling, and DAX writeback ranges.
- Important symbols/config: event classes `dax_pmd_fault_class`, `dax_pmd_load_hole_class`, `dax_pte_fault_class`, `dax_writeback_range_class`; concrete events distinguish enter/done and fallback cases.
- Dependencies/integration: uses `inode`, `vm_fault`, `folio`, `VM_SHARED`, `FAULT_FLAG_TRACE`, and `VM_FAULT_RESULT_TRACE`. It exposes DAX fault-resolution behavior at page-table granularity.
- Risks/study notes: printed addresses and `pgoff` values are key for correlating mmap faults with persistent-memory layout; PMD vs PTE traces imply hugepage fallback behavior. Study the paired enter/done events and the explicit hole/fallback cases to understand DAX miss handling.
