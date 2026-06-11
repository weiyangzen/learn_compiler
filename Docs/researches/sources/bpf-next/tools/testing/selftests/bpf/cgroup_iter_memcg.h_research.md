# Research: sources/bpf-next/tools/testing/selftests/bpf/cgroup_iter_memcg.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_iter_memcg.h`
- Purpose: tiny shared schema describing selected memory-cgroup counters for tests/iterators.
- Important symbols: `struct memcg_query` with `nr_anon_mapped`, `nr_shmem`, `nr_file_pages`, `nr_file_mapped`, `pgfault`.
- Dependencies/integration: intended as a common layout between userspace and BPF/test code.
- Risks/study notes: comment says it only includes “some” node/vm stats, so readers should not treat it as exhaustive.
