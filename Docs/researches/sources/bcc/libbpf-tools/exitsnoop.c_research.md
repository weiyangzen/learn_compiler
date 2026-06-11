# Research: sources/bcc/libbpf-tools/exitsnoop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/exitsnoop.c`
- Purpose/role: loads/attaches the exit tracer, applies filters, and prints live exit records with decoded signal/code semantics.
- Key points: it uses `ensure_core_btf`, fills rodata, optionally pushes a cgroup FD, and prints age from `exit_time - start_time`; signal decoding interprets low bits as signal/core-dump flags. Risks/study notes: age is based on kernel monotonic timestamps, and userspace output meaning differs between process mode and `-T` threaded mode.
