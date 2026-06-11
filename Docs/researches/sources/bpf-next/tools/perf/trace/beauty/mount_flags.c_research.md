# Research: sources/bpf-next/tools/perf/trace/beauty/mount_flags.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/mount_flags.c`
Formats mount flags through a generated `MS_*` array and exposes `syscall_arg__mask_val_mount_flags()` to strip the historical `MS_MGC_VAL` magic from old-style mount calls. It depends on `sys/mount.h`, `linux/log2.h`, and generated data; the interesting integration point is that callers should normalize flags through `mask_val` before formatting to avoid showing obsolete magic bits as real options.
