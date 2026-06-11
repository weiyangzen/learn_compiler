# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/res_spin_lock.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/res_spin_lock.c`
- Purpose: tests resource spin-lock deadlock detection, both simple same-order cases and multithreaded ABBA contention.
- Key symbols/config: `test_res_spin_lock_failure()` delegates fail cases; `spin_lock_thread()` repeatedly test-runs `res_spin_lock_test_AB`; `test_res_spin_lock_success()` runs `res_spin_lock_test`, `res_spin_lock_test_held_lock_max`, then 16 threads against `AB` while the main thread runs `BA` until `-EDEADLK` appears in retval and `skel->bss->err`.
- Dependencies/integration: `res_spin_lock.skel.h`, `res_spin_lock_fail.skel.h`, `network_helpers.h`, `READ_ONCE/WRITE_ONCE`, `get_nprocs()`, pthreads.
- Risks/study notes: concurrency/timing dependent; `skip` is static/global and not reset here, so repeated entry in one process would matter, though selftests usually call once.
