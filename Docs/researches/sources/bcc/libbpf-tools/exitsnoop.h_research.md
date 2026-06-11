# Research: sources/bcc/libbpf-tools/exitsnoop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/exitsnoop.h`
- Purpose/role: event ABI for process/thread exit tracing.
- Key points: `struct event` carries start/exit times, pid/tid/ppid, signal bits, exit code, and comm. Study note: userspace reconstructs “code N” vs “signal X” from the split `sig`/`exit_code` fields, so preserving that packing matters.
