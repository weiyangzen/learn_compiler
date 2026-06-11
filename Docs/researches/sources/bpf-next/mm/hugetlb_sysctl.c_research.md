# Research: sources/bpf-next/mm/hugetlb_sysctl.c

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_sysctl.c`
- Purpose: `/proc/sys/vm` control surface for default-hstate HugeTLB knobs.
- Important symbols/configuration: `movable_gigantic_pages`, handlers for `nr_hugepages`, `nr_hugepages_mempolicy` (NUMA only), `nr_overcommit_hugepages`, and `hugetlb_shm_group`; `hugetlb_table[]` is registered under `vm`.
- Dependencies: sysctl core, `__nr_hugepages_store_common()` from hugetlb core, `hugetlb_lock`, and `hstate_is_gigantic_no_runtime()`.
- Integration role: thin adapter layer from sysctl text I/O into hugetlb core pool resizing/accounting.
- Risks: only the default hstate is exposed here; writes go through shared core logic, so resize-side locking/validation is not local to this file; overcommit changes are rejected for gigantic pages without runtime support.
- Study notes: the custom `proc_hugetlb_doulongvec_minmax()` avoids races by copying the table before dispatching to generic sysctl parsing.
