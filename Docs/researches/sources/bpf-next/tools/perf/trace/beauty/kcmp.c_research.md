# Research: sources/bpf-next/tools/perf/trace/beauty/kcmp.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/kcmp.c`
Formats `kcmp(2)` arguments: `syscall_arg__scnprintf_kcmp_type` converts the comparison type through a generated `KCMP_*` array and masks idx arguments when the type is not `KCMP_FILE`, while `syscall_arg__scnprintf_kcmp_idx` resolves file descriptors to pid-scoped fd names only for `KCMP_FILE`. It integrates with `machine.h`, `uapi/linux/kcmp.h`, and generated lookup data; the key behavioral note is that argument masking is semantic, not cosmetic, so downstream formatting intentionally suppresses irrelevant idx1/idx2 values.
