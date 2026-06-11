# Research: sources/bpf-next/tools/testing/selftests/mm/hugepage-mremap.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-mremap.c`
- Purpose: exercise `mremap()` on hugetlb mappings, including move-to-fixed-address and negative behavior after unmap, with extra `userfaultfd` registration in the scenario.
- Important symbols/config: variable length in MiB, default 10 MiB; source mappings `haddr`/`daddr` are hugetlb shared memfd mappings meant to encourage PMD sharing, destination `vaddr` is anonymous shared; `register_region_with_uffd()` sets up UFFD and registers a separate anonymous mapping.
- Dependencies: `kselftest.h`, `vm_util.h`, `userfaultfd` UAPI, memfd hugetlb.
- Integration role: covers hugetlb `mremap()` move behavior and a failure case after unmapping.
- Risks: `register_region_with_uffd(haddr, length)` ignores caller-provided `haddr` and remaps a fresh anonymous range locally, so it is not actually registering the hugetlb region; suggested fixed virtual addresses are heuristic and may not map as requested on all systems.
- Study notes: the real test path is `mremap(haddr -> vaddr)` followed by data verification; the UFFD helper looks more like collateral setup than direct validation of the moved mapping.
