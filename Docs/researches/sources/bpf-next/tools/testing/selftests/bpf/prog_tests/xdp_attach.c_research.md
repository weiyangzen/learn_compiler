# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_attach.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_attach.c`
- Purpose: tests attach/replace/detach semantics for XDP programs, including `old_prog_fd` checks and error-message reporting from failed link creation.
- Important symbols/config: `test_xdp_attach()` loads three copies of the same XDP object, tracks their program IDs, and verifies guarded replacement/removal on loopback; `test_xdp_attach_fail()` uses a tracing skeleton plus perf buffer to capture a kernel-emitted error string after invalid `bpf_link_create()` flags.
- Dependencies/integration: depends on `test_xdp_attach_fail.skel.h`, perf-buffer plumbing, and standard XDP attach/query libbpf APIs.
- Risks/study notes: the first half validates race-prevention semantics around `old_prog_fd`; the failure-path test asserts on a string prefix, so wording changes in kernel trace output could break it.
