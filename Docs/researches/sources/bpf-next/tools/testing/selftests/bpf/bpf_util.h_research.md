# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_util.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_util.h`
- Purpose: common userspace helpers used throughout the selftests: CPU count detection, `strscpy`, percpu-value declarations, array/offset macros, and `sys_gettid`.
- Important symbols: `bpf_num_possible_cpus()`, `sized_strscpy()` and the variadic `strscpy` macro, `BPF_DECLARE_PERCPU`, `bpf_percpu`, `ARRAY_SIZE`, `offsetofend`, `sys_gettid()`.
- Dependencies/integration: depends on libbpf for `libbpf_num_possible_cpus()` and on `linux/args.h` for the variadic macro plumbing.
- Risks/study notes: `bpf_num_possible_cpus()` exits the process on failure rather than propagating an error. The header explicitly poisons plain `gettid` to force call sites onto `sys_gettid()`.
