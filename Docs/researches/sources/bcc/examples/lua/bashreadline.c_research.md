# Research: sources/bcc/examples/lua/bashreadline.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/bashreadline.c`
- Purpose: BPF-side uretprobe body for capturing strings returned by bash `readline()`.
- Key symbols/config: `struct str_t { u64 pid; char str[80]; }`, `BPF_PERF_OUTPUT(events)`, and `printret()` reading `PT_REGS_RC(ctx)` with `bpf_probe_read_user`.
- Integration/risk/study notes: assumes return register carries a valid user pointer and truncates commands to 79 bytes plus NUL.
