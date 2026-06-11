# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempted_bpf_ma_op.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempted_bpf_ma_op.c`
- Purpose: stress test for concurrent BPF memory-allocation operations under preemption/concurrency pressure.
- Key symbols/config: `ALLOC_THREAD_NR=4`, `ALLOC_LOOP_NR=512`; `run_alloc_prog()` pins threads to CPU 0 and repeatedly runs per-thread test programs `test0`..`test3`; shared stop/error flag is `skel->bss->nomem_err`.
- Dependencies/integration: `preempted_bpf_ma_op.skel.h`, `bpf_prog_test_run_opts()`, dynamic program lookup by name, pthread creation/join.
- Risks/study notes: concurrency-sensitive; it ORs runtime and BPF return errors into `run_err`, so any transient issue is sticky and visible after joins.
