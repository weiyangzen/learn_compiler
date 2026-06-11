# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_autoattach.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_autoattach.c`
Minimal raw tracepoint auto-attach object. `prog1` and `prog2` toggle booleans on `sys_enter` and `sys_exit`, respectively; its purpose is validating that libbpf auto-attachment finds both programs.
