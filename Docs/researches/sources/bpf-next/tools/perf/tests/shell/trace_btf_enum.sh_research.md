# Research: sources/bpf-next/tools/perf/tests/shell/trace_btf_enum.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace_btf_enum.sh`
Tests enum augmentation in `perf trace` using BTF. It requires `/sys/kernel/btf/vmlinux`, root, and perf trace support, then tries a Landlock syscall workload and a non-syscall tracepoint (`timer:hrtimer_start`) and checks that enum fields render as symbolic names like `LANDLOCK_RULE_*` or `HRTIMER_MODE_*`. Dependencies are kernel BTF and perf trace’s BTF decoding. Integration role is semantic rendering validation for enum fields from both syscalls and tracepoints. Risk: Landlock availability is conditional, so the syscall half may be skipped implicitly.
