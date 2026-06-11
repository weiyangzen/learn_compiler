# Research: sources/bpf-next/tools/testing/selftests/kvm/rseq_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/rseq_test.c`
- Purpose: stress test for host `rseq` CPU-id correctness while a KVM vCPU thread is repeatedly migrated across CPUs during `KVM_RUN`.
- Key pieces: `migration_worker()` cycles affinity across `possible_mask`, toggles `seq_cnt` around `sched_setaffinity()`, and sleeps 1-10us to widen interesting timing windows; the main loop runs a trivial guest that exits via `GUEST_SYNC`, then compares `sys_getcpu()` with `rseq_current_cpu_raw()` while verifying `seq_cnt` stability.
- Dependencies / risks / notes: depends on bundled `../rseq/rseq.c`, pthreads, affinity APIs, and KVM selftests; this is intentionally timing-dependent and mitigates flakiness with very high migration counts plus optional `/dev/cpu_dma_latency`; the key study point is the odd/even `seq_cnt` protocol, which makes races observable without needing guest architecture-specific exits.
