# Research: sources/bcc/libbpf-tools/capable.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/capable.bpf.c`
- Purpose/role: traces `cap_capable()` checks, optionally filters by cgroup/PID, records uniqueness, and can capture kernel/user stack IDs.
- Key points: `start` carries entry args across kprobe/kretprobe, `events` emits `struct cap_event`, `stackmap` stores stack traces, `info` stores stack-linked event metadata keyed by `struct key_t`, and `seen` suppresses duplicates by capability plus PID/cgroup. Risks/study notes: uniqueness behavior depends on `enum uniqueness`, stack capture is optional but high-cardinality, and old/new kernel capability-option semantics are explicitly split by `LINUX_KERNEL_VERSION`.
