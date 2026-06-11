# Research: sources/bpf-next/mm/hugetlb_vmemmap.h

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/hugetlb_vmemmap.h`
Public HVO interface and feature gating. Defines `HUGETLB_VMEMMAP_RESERVE_SIZE/PAGES`, declares optimize/restore APIs when `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP` is enabled, and provides no-op stubs otherwise.

Important helpers are `hugetlb_vmemmap_size()`, `hugetlb_vmemmap_optimizable_size()`, and `hugetlb_vmemmap_optimizable()`. Integration role is to let the rest of mm/hugetlb code call HVO APIs unconditionally while compile-time config selects real behavior versus inert stubs.

Risk is mostly semantic: the “optimizable size” depends on `sizeof(struct page)` being power-of-two and larger huge pages yielding metadata beyond the reserved page. Study note: this header encodes the external contract; the `.c` file holds the complex remap logic.
