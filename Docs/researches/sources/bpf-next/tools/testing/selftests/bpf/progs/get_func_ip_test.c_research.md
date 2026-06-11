# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_test.c`
Purpose: wide `bpf_get_func_ip()` coverage across fentry, fexit, kprobe, kretprobe, fmod_ret, wildcard kprobe, and uprobes. Important symbols are many `test*_result` globals, exported `__ksym` function symbols, `CONFIG_X86_KERNEL_IBT` kconfig usage, and `uprobe_trigger`; integration is ABI address reporting, with study notes on kprobe wildcard returning `0` and uprobe address comparison against user symbol locations.
