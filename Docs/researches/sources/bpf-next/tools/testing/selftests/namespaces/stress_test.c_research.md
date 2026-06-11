# Research: sources/bpf-next/tools/testing/selftests/namespaces/stress_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/stress_test.c`
- Purpose: load-oriented stress coverage for active-reference cleanup and `listns()` correctness under churn.
- Important symbols/config: rapid create/destroy loops, concurrent workers, mixed namespace types, nested userns creation via `get_userns_fd()`, and pagination with small batch sizes.
- Dependencies/integration: uses the same `setup_userns()`/`sys_listns()`/kselftest building blocks as the functional suites, but focuses on baseline-vs-after counts and high concurrency.
- Risks/study notes: most pass criteria are “return to baseline count” or “no duplicates,” so transient corruption could evade detection. Synchronization frequently uses socketpairs and short sleeps; failures can be noisy and environment-sensitive.
