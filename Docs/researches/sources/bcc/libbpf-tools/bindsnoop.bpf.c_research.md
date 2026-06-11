# Research: sources/bcc/libbpf-tools/bindsnoop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bindsnoop.bpf.c`
- Purpose/role: traces IPv4/IPv6 bind paths and emits bind metadata, including socket options and bound address/port.
- Key points: maps are `cgroup_map` for filtering, `sockets` keyed by TID to carry the `struct socket *` across entry/exit, `ports` for port filters, and `events` for output; `probe_exit` assembles `struct bind_event` using CO-RE reads plus `core_fixes.bpf.h` helpers for `inet_sock` bitfields. Risks/study notes: state is keyed by TID and cleaned on exit, so missed exits or map pressure can drop events; behavior depends on kernel field compatibility for bind flags and address storage.
