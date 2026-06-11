# Research: sources/bcc/libbpf-tools/funclatency.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/funclatency.bpf.c`
- Purpose/role: generic function-latency histogram probe that times one attach target using either fentry/fexit or kprobe/kretprobe dummy sections.
- Key points: `starts` maps PID to start time, `hist[MAX_SLOTS]` is a BSS histogram, and rodata flags are `targ_tgid`, `units`, and `filter_cg`; `entry()` records timestamps, `exit()` computes delta, scales by `USEC/MSEC`, buckets with `log2l`, and deletes state. Risks/study notes: correct integration depends on external userspace retargeting the dummy section names to a real function and on `funclatency.h` providing compatible `MAX_PIDS/MAX_SLOTS/unit` constants.
