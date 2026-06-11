# Research: sources/bcc/libbpf-tools/softirqs.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/softirqs.c`
User-space driver for softirq summaries. `env` controls histogram vs totals, ns vs us, optional count column, CPU filter, and interval/count behavior; it chooses BTF tracepoints when available and otherwise raw tracepoints, then reads directly from memory-mapped BSS. Integration depends on `softirqs_bpf__bss` staying layout-compatible with the BPF globals; the Linux 5.7+ mmap requirement is enforced explicitly.
