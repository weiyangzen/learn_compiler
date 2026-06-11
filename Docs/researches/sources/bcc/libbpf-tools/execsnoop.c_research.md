# Research: sources/bcc/libbpf-tools/execsnoop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/execsnoop.c`
- Purpose/role: CLI for exec tracing with filters/formatting for time, UID, quoting, and substring matching.
- Key points: rodata carries `ignore_failed`, `targ_uid`, `max_args`, and cgroup filtering; `print_args()` reconstructs argv from the flattened NUL-separated buffer; `time_since_start()` provides relative time. Risks/study notes: both `-n` and `-l` filters are applied against `e->comm` in visible code, so the documented “arguments contains line” behavior is not actually implemented here.
