# Research: sources/bpf-next/tools/perf/trace/beauty/fsmount.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fsmount.c`
Purpose: formatter for `fsmount`/mount attribute flags, including special treatment of the zero-valued `MOUNT_ATTR_RELATIME`. Important symbols are fallback `MOUNT_ATTR__ATIME` and `MOUNT_ATTR_RELATIME`, generated `fsmount_arrays.c`, `fsmount__scnprintf_attr_flags`, and `syscall_arg__scnprintf_fsmount_attr_flags`; dependencies include `sys/mount.h`. Study note: the code deliberately skips direct table formatting for pure atime-mode zero values, then appends `"RELATIME"` manually.
