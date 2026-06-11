# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wakeup_source.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wakeup_source.c`
- Purpose: tests wakeup-source iteration kfunc support and verifier rejection cases.
- Important symbols/config: `lock_ws()`/`unlock_ws()` manipulate `/sys/power/wake_lock`; `process_sample()` scans ringbuf samples for a named wakeup source and records active/total time; main test first checks vmlinux BTF for `bpf_wakeup_sources_get_head`.
- Dependencies/integration: depends on `test_wakeup_source.skel.h`, `wakeup_source_fail.skel.h`, and the ABI from `progs/wakeup_source.h` (`struct wakeup_event_t`).
- Risks/study notes: environment-sensitive because `/sys/power/wake_lock` and the kfunc must exist; the actual iteration is driven by `bpf_prog_test_run_opts()` on the BPF program, then drained via libbpf ring buffer.
