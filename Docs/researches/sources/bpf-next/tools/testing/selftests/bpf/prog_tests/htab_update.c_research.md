# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/htab_update.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/htab_update.c`
Purpose: tests hash-map update reentrancy detection and concurrent update stability. Key pieces are `test_reenter_update()` expecting nested `bpf_map_update_elem()` to surface `-EDEADLK`, and `test_concurrent_update()` running four CPU-pinned updater threads. Dependencies: `htab_update.skel.h`, a BPF program attached to `bpf_obj_free_fields`, and pthreads. Risks/study notes: the first subtest depends on replace-vs-insert distinction to trigger free-path reentrancy; the second is a coarse stability test that only fails on returned update errors.
