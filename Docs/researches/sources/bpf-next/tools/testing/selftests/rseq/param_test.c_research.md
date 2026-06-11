# Research: sources/bpf-next/tools/testing/selftests/rseq/param_test.c

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/param_test.c`
- Purpose: main rseq stress/selftest binary. It exercises per-CPU/per-mm-cid primitives through higher-level workloads: sharded spinlock, per-CPU increment, lockless list, buffer, memcpy buffer, and membarrier-assisted pointer swapping.
- Important symbols/config: global CLI options (`opt_test`, `opt_threads`, `opt_reps`, `opt_disable_rseq`, `opt_disable_mod`, `opt_mo`, `opt_rseq_legacy`), TLS counters (`signals_delivered`, `nr_abort`), and architecture-specific `RSEQ_INJECT_*` macros used to inject delay/yield/signal windows into critical sections.
- Dependencies/integration: includes `rseq.h`; all concurrency primitives are thin wrappers over exported rseq helpers such as `rseq_cmpeqv_storev`, `rseq_addv`, `rseq_cmpnev_storeoffp_load`, `rseq_cmpeqv_trystorev_storev`, `rseq_cmpeqv_trymemcpy_storev`, and optionally `rseq_offset_deref_addv`. `BUILDOPT_RSEQ_PERCPU_MM_CID` switches indexing from `cpu_id` to `mm_cid`.
- Risks: relies on `CPU_SETSIZE` fixed arrays and affinity stability; some tests abort on transient setup/resource failures rather than reporting; membarrier test assumes architecture support and can skip or abort depending on kernel behavior; signal/yield/sleep injection intentionally perturbs forward progress.
- Study notes: good entry point for understanding how the raw rseq primitives compose into data-structure operations. The `this_cpu_*` helpers show the expected retry loop pattern: sample CPU/cid, attempt rseq operation, retry on abort, treat positive return as compare failure.
