# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/trace_printk.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trace_printk.c`
Purpose: validates `bpf_trace_printk()` handling of ASCII, UTF-8, and invalid format-specifier bytes. Important symbols: globals capturing return values and run counts; format strings `fmt`, `utf8_fmt`, `invalid_spec_fmt`; `sys_enter` fentry hook on nanosleep. Dependencies/integration: uses `SYS_PREFIX` from `bpf_misc.h` to pick syscall symbol. Risks/study: the negative case is specifically non-ASCII byte after `%`; returns are observable test outputs.
