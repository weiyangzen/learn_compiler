# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lock.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lock.c`
- Purpose: concurrency test for map spin-lock correctness under parallel BPF execution and userspace map access with `BPF_F_LOCK`.
- Important symbols/config: four `spin_lock_thread()` workers repeatedly `bpf_prog_test_run_opts()` the same program; two `parallel_map_access()` workers repeatedly locked-look up hash/array maps and verify a consistency invariant across `vars[1..16]`.
- Dependencies/integration: loads raw object `test_map_lock.bpf.o`, finds maps by name, seeds `hash_map`, and uses pthreads.
- Risks/study notes: detects torn reads via a simple replicated-random-value invariant; compact but effective example of selftests stress-driving both kernel-side and userspace lock-aware map access.
