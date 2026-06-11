# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_bpf2bpf.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_bpf2bpf.c`
- Purpose: large harness for tracing and function-replacement against other BPF programs. `test_fexit_bpf2bpf_common()` loads a target BPF object, sets attach targets for all programs in another object, attaches them, optionally runs the target, and validates data-map counters and `bpf_link_info`; many wrappers cover simple tracing, freplace, multi-attach, incompatible loads, cgroup-program fentry, and progmap ownership.
- Dependencies/integration: uses multiple skeletons/objects (`bind4_prog`, `freplace_progmap`, `xdp_dummy`, many raw `.bpf.o` files), BTF lookups, `bpf_program__attach_trace()`, `bpf_program__attach_freplace()`, and `bpf_prog_test_run_opts()`. Risks/study notes: this is a central BPF-to-BPF ABI test; pay attention to attach-target IDs, verifier-failure substring checks, and the distinction between tracing target compatibility and map owner-type propagation.
