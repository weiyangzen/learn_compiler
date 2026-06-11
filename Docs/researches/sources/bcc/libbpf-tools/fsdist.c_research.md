# Research: sources/bcc/libbpf-tools/fsdist.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsdist.c`
- Purpose/role: selects a filesystem/op mapping, chooses fentry vs manual kprobe attachment, loads the generic histogram program, and prints per-op latency histograms.
- Key points: `fs_configs[]` maps FS names to concrete read/write/open/fsync/getattr symbols; alias parsing lets symlinked names like `ext4dist` preselect the FS; `print_hists` consumes BSS histograms and resets them in place. Risks/study notes: support varies by filesystem because some ops are `NULL`, and attach success depends on module/function names remaining stable.
