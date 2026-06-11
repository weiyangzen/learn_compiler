# Research: sources/bpf-next/tools/testing/selftests/memfd/common.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/common.c`
Purpose: shared memfd helpers for hugepage-aware tests.

Important symbols/configuration: global `hugetlbfs_test`; `default_huge_page_size()` parses `/proc/meminfo`; `sys_memfd_create()` optionally ORs `MFD_HUGETLB` before raw syscall.

Dependencies: `/proc/meminfo`, `linux/memfd.h`, raw syscall ABI.

Integration role: central toggle for running the same memfd tests against anonymous memfd and hugetlb-backed memfd.

Risks: parsing relies on exact `"Hugepagesize:"` formatting; global mutable `hugetlbfs_test` affects all callers process-wide.

Study notes: tiny file, but it is the switch that lets `memfd_test` and `fuse_test` reuse logic for hugetlb mode.
