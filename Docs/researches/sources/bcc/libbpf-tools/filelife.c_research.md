# Research: sources/bcc/libbpf-tools/filelife.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filelife.c`
- Purpose/role: userspace wrapper for file lifetime tracing, including optional full-path display and ringbuf/perf fallback.
- Key points: it uses `ensure_core_btf`, constructs a `bpf_buffer` from `events`+`heap`, sets rodata `targ_tgid/full_path`, optionally disables `security_inode_create`, and prints each event via `print_full_path` when requested. Risks/study notes: this tool depends on the compat buffer contract and on path-reconstruction helpers for full-path mode.
