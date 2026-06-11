# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_hugetlb_options.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_hugetlb_options.c`
- Purpose: exercises MTE behavior on `MAP_HUGETLB` mappings, including tag access, `PROT_MTE` preservation, and child inheritance.
- Important symbols/config: hugetlb sysctl helpers, `default_huge_page_size()`, `allocate_hugetlb()/free_hugetlb()`, `check_hugetlb_memory_mapping`, `check_clear_prot_mte_flag`, `check_child_hugetlb_memory_mapping`.
- Dependencies: `/proc/sys/vm/nr_hugepages`, `/proc/meminfo`, MTE helper layer, signal handlers.
- Integration role: validates a non-default memory backend where MTE support can diverge from standard anonymous mappings.
- Risks/study notes: test mutates global hugetlb configuration and needs adequate privilege/system capacity; early skip path explicitly probes whether `PROT_MTE | MAP_HUGETLB` is supported before running the suite.
