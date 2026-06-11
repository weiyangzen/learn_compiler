# Research: sources/bpf-next/tools/testing/selftests/memfd/run_hugetlbfs_test.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/run_hugetlbfs_test.sh`
Purpose: prepares huge pages, runs memfd tests in hugetlb mode, and restores hugepage counts.

Important symbols/configuration: requires `hpages_test=8`; reads `HugePages_Free`, possibly adjusts `/proc/sys/vm/nr_hugepages`, runs `./memfd_test hugetlbfs` and `./run_fuse_test.sh hugetlbfs`.

Dependencies: root access, `/proc/meminfo`, `/proc/sys/vm/nr_hugepages`.

Integration role: orchestration wrapper for hugetlb-backed variants of both main memfd tests and FUSE race test.

Risks: error message prints `$needpgs`, which is undefined and likely meant `$hpages_needed`; mutates global hugepage pool; assumes page allocation can be restored cleanly.

Study notes: this wrapper is the bridge from generic tests to hugetlb-backed execution.
