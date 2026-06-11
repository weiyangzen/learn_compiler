# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_rqspinlock.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_rqspinlock.c`
- **Purpose:** Stress module for `rqspinlock` behavior under normal and NMI contexts, collecting latency histograms per CPU.
- **Key symbols/config:** Three locks `lock_a/b/c`; modes `AA`, `ABBA`, `ABBCCA`; per-CPU histogram state `rqsl_cpu_hist`; kthreads plus perf-event NMIs; module params `test_mode`, `normal_delay`, `nmi_delay`.
- **Dependencies/integration/risk notes:** Integrates perf hardware counters, kthreads, NMI callbacks, and raw rqspinlock APIs. Main risks are high privilege/hardware dependence and deliberate contention/sleeps; output is diagnostic via `pr_err` histogram dumping on module exit.
