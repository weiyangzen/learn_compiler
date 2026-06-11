# Research: sources/bpf-next/tools/testing/selftests/mm/merge.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/merge.c`
- Purpose/integration: large regression suite for VMA merge logic, covering `mprotect`, `mremap`, fork/anon_vma interactions, KSM-enabled merges, uprobe interactions, and `mseal`-aware merges.
- Key points: `map_carveout()` creates a PROT_NONE sandbox for fixed mappings, `do_fork()` reopens the procmap query interface in children, and nearly every test validates final VMA boundaries with `find_vma_procmap()`; dependencies are `kselftest_harness.h`, `vm_util.h` procmap helpers, `prctl(PR_SET_MEMORY_MERGE)`, optional `__NR_mseal`, and perf uprobe sysfs type lookup; risks/study notes: many cases encode subtle anon_vma/vm_pgoff merge preconditions, and several tests depend on GNU pointer arithmetic plus environment support for niche MM features.
