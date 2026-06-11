# Research: sources/bpf-next/tools/testing/selftests/mm/rmap.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/rmap.c`
Purpose: harness tests for reverse-mapping stability across process trees, NUMA migration, shared backends, and KSM. Important pieces are `global_data`, `propagate_children()` which builds a randomized fork tree and synchronizes a chosen worker via a semaphore/pipe scheme, `try_to_move_page()`/`move_region()` using `move_pages(2)`, and checks that PFNs remain consistent in descendants after migration. Dependencies are `kselftest_harness.h`, `libnuma`, SysV semaphores, `vm_util.h` (`pagemap_get_pfn`, KSM helpers), `prctl(PR_SET_MEMORY_MERGE)`, shared memory, and regular files. Study notes: the test is integration-heavy and mostly validates that migration/KSM do not break rmap-backed visibility across complex fork trees rather than asserting exact NUMA placement beyond PFN consistency.
