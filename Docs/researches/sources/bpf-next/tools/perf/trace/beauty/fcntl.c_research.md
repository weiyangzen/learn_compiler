# Research: sources/bpf-next/tools/perf/trace/beauty/fcntl.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fcntl.c`
Purpose: formats `fcntl` commands and, contextually, the third argument or syscall return value for command-specific semantics. Important symbols are `fcntl__scnprintf_getfd`, `fcntl__scnprintf_getlease`, `syscall_arg__scnprintf_fcntl_cmd`, and `syscall_arg__scnprintf_fcntl_arg`; dependencies include `linux/fcntl.h`, `open__scnprintf_flags`, and `syscall_arg__set_ret_scnprintf`. Study note: command decoding mutates both `arg->mask` and the return-value formatter, so this file is a good example of beautifiers encoding syscall semantics rather than just name lookup.
