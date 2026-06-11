# Research: sources/bcc/libbpf-tools/bindsnoop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bindsnoop.c`
- Purpose/role: userspace CLI for bind tracing, wiring argv filters into rodata/maps and printing decoded bind events.
- Key points: `obj->rodata` carries `filter_cg`, `target_pid`, `ignore_errors`, and `filter_by_port`; cgroup FD and selected ports are pushed into BPF maps before `bindsnoop_bpf__attach`. Risks/study notes: port parsing mutates/tokenizes user input with `strtok`, port validation is minimal, and output semantics depend on userspace decoding of `opts`, protocol, and IPv4/IPv6 address width.
