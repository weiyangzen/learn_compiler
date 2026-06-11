# Research: sources/bpf-next/tools/testing/selftests/kvm/dirty_log_perf_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/dirty_log_perf_test.c`
Purpose: measures dirty logging overhead while memstress guests dirty memory, including optional manual-protect clear costs. Important symbols: `vcpu_worker()`, `test_params`, `run_test()`, `dirty_log_manual_caps`, and the iteration protocol using `iteration` plus per-vCPU completion tracking. Dependencies/integration: built on `memstress`, guest modes, dirty log caps (`KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2`), and optional nested mode or vCPU pinning. Risks/study notes: the first phase forces 100% writes to avoid later COW noise; disabling dirty logging can optionally run concurrently with guest memory access and drastically change runtime; output is aggregate timing, not dirty-set correctness.
