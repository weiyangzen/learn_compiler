# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/local_kptr_stash.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/local_kptr_stash.c`
- Purpose: validates local kptr stashing/unstashing/refcount behavior with both success and verifier-failure suites.
- Important symbols/config: several focused runners (`stash_rb_nodes`, `stash_plain`, `stash_local_with_root`, `unstash_rb_node`, `refcount_acquire_without_unstash`, `stash_refcounted_node`) all use `bpf_prog_test_run_opts()` and inspect return values like `42`/`2`.
- Dependencies/integration: depends on `local_kptr_stash.skel.h`, `local_kptr_stash_fail.skel.h`, and packet-backed test runs using `pkt_v4`.
- Risks/study notes: host side mostly asserts sequencing and return-value contracts; the test names show the semantic surface: stash plain values, stash tree nodes, unstash, and refcount acquisition without removal.
