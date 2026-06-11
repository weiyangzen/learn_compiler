# Research: sources/bcc/libbpf-tools/bashreadline.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bashreadline.bpf.c`
- Purpose/role: CO-RE BPF uretprobe that captures the returned line from `readline` and emits `{pid,str}` records for userspace.
- Key points: `events` is a perf-event array; `BPF_URETPROBE(printret, const void *ret)` filters strictly on `comm == "bash"` and uses `bpf_probe_read_user_str` into `struct str_t`. Risks/study notes: hard-coded bash-name filter misses other shells/process names, `MAX_LINE_SIZE` truncates commands, and userspace must attach this section to the right readline symbol.
