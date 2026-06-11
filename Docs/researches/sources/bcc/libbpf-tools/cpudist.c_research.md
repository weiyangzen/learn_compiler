# Research: sources/bcc/libbpf-tools/cpudist.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cpudist.c`
- Purpose/role: configures mode flags/map sizes, chooses raw tracepoint vs BTF tracepoint attach, and prints per-interval CPU time histograms.
- Key points: userspace sets `obj->rodata` for cgroup/process/thread/offcpu/ms/PID filtering, sizes `start`/`hists` from `/proc/sys/kernel/pid_max`, and clears histograms after each print via `print_log2_hists`. Risks/study notes: per-process/thread modes can create very large hash maps, and the output is interval-scoped because entries are deleted after printing.
