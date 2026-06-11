# Research: sources/bpf-next/samples/bpf/task_fd_query_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/task_fd_query_user.c`
- Purpose: userspace regression test for `bpf_task_fd_query()`, covering kprobe/kretprobe/uprobe/uretprobe descriptors created through both tracingfs/debugfs-style events and perf PMU probe events.
- Key pieces: `progs[]`/`links[]` hold the loaded sample BPF programs from `argv[0]_kern.o`; `bpf_find_probe_type()` and `bpf_get_retprobe_bit()` read PMU metadata from sysfs; `test_debug_fs_kprobe()`, `test_nondebug_fs_probe()`, and `test_debug_fs_uprobe()` validate returned `buf`, `fd_type`, `probe_offset`, and `probe_addr`.
- Integration/risk/study notes: depends on libbpf, perf-event syscalls, kallsyms helpers, tracingfs, and kernel probe PMUs; it assumes the paired kernel object exposes two attachable probe programs and hard-codes symbol names plus an x86-64-only offset case; uprobe offset calculation is intentionally non-portable and the comment admits proper ELF parsing is the real solution.
