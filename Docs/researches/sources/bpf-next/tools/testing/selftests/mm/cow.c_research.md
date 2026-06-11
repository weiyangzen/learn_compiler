# Research: sources/bpf-next/tools/testing/selftests/mm/cow.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/cow.c`
Purpose: extensive MM regression suite for COW correctness under fork, THP, hugetlb, vmsplice, io_uring fixed buffers, and longterm GUP pins.

Important symbols/configuration: dynamic environment discovery (`pagesize`, `pmdsize`, THP/hugetlb sizes, huge zeropage, `gup_test`); synchronization via `comm_pipes`; major test families `anon_test_cases`, `anon_thp_test_cases`, `non_anon_test_cases`; runners for base pages, swapped pages, THP variants, hugetlb, zeropage, memfd, tmpfile; helper APIs from `vm_util.h` and `thp_settings.h`.

Dependencies: `/proc/self/pagemap`, debugfs `gup_test`, THP settings interfaces, optional liburing, memfd, vmsplice, `MADV_COLLAPSE`, hugetlb support.

Integration role: high-value MM selftest that encodes many subtle exclusivity/unsharing invariants across multiple page types and pinning mechanisms.

Risks: highly feature- and config-dependent; some cases intentionally `XFAIL` for hugetlb/vmsplice; success depends on nuanced kernel behaviors like swap availability and THP collapse support.

Study notes: best file in this group for understanding modern kernel COW correctness surface area; its structure separates “how to create a page state” from “what invariant to check.”
