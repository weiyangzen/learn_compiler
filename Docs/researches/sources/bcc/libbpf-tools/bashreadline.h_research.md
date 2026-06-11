# Research: sources/bcc/libbpf-tools/bashreadline.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bashreadline.h`
- Purpose/role: shared BPF/userspace event ABI for bash command capture.
- Key points: `MAX_LINE_SIZE` bounds copied command text; `struct str_t { __u32 pid; char str[MAX_LINE_SIZE]; }` must stay layout-compatible across kernel/userspace. Study note: any size change alters perf-event payload expectations in both probe and printer.
