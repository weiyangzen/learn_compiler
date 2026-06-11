# Research: sources/bpf-next/include/linux/hugetlb_cgroup.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hugetlb_cgroup.h`
Purpose: hugetlb-specific cgroup accounting interface for page usage, reservation usage, events, and migration bookkeeping. Important symbols: `struct hugetlb_cgroup`, per-hstate `page_counter` arrays for actual and reserved pages, event counters/files, folio accessors (`hugetlb_cgroup_from_folio*`, `set_hugetlb_cgroup*`), and charge/commit/uncharge APIs. Dependencies/integration: depends on cgroup core/page counters plus hugetlb `resv_map`/`file_region`; used by hugetlb allocation, reservation, and migration code to keep cgroup accounting synchronized with folio lifetime. Risks/study notes: all real behavior disappears behind `CONFIG_CGROUP_HUGETLB`; folio accessors assert hugetlb folios, so mixed-page misuse is a bug; reservation uncharge information can live in `resv_map`, which is a key place to trace shared/private mapping accounting.
