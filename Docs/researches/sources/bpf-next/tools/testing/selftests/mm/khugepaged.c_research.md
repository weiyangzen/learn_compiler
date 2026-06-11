# Research: sources/bpf-next/tools/testing/selftests/mm/khugepaged.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/khugepaged.c`
- Purpose: large THP/khugepaged selftest suite covering khugepaged collapse and `MADV_COLLAPSE` for anonymous, file, and shmem memory with many corner cases.
- Important symbols/config: `struct mem_ops` abstracts anon/file/shmem setup, faulting, cleanup, and hugepage checks; `struct collapse_context` abstracts khugepaged vs direct madvise collapse; extensive helpers manage THP settings, file backing, readahead suppression, swap checks, and validation of preserved contents.
- Dependencies: `vm_util.h`, `thp_settings.h`, `/sys/kernel/mm/transparent_hugepage/*`, `/proc/self/smaps`, optional tmpfs/read-only-file THP support, `memfd_create`, `MADV_COLLAPSE`.
- Integration role: central MM selftest for collapse policy, scan thresholds (`max_ptes_none/swap/shared`), fork/CoW behavior, compound-page splits, swap-in, existing THPs, and page-cache-installed huge PMDs.
- Risks: very environment-sensitive; mutates many global THP/khugepaged settings and relies on cleanup; some tests only make sense when kernel config/features such as file THP or `MADV_COLLAPSE` exist.
- Study notes: understand `mem_ops` + `collapse_context` first; then the suite decomposes into “what pages exist in the PTE table” and “which collapse engine is being exercised”.
