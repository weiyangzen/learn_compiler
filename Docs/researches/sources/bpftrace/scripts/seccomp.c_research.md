# Research: sources/bpftrace/scripts/seccomp.c

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/seccomp.c`
Purpose: wrapper to inject `bpf(2)` failures for testing by loading seccomp filters before `execve()`. Important symbols/config: `bpf_commands[]` maps kernel `BPF_*` opcodes to CLI names, `lookup_cmd()`, `add_errno()`, `-k` kill rule, `-e command:errno`, and `-l` listing. Dependencies/integration: depends on `libseccomp`, `<linux/bpf.h>`, and executes another program with filters installed; useful for negative-path testing in bpftrace startup/runtime. Risks/study notes: `strncpy()` buffer is not explicitly NUL-terminated in `add_errno()`, `execve()` uses `NULL` env, several functions print errors but do not propagate strongly, and `main()` lacks an explicit return.
