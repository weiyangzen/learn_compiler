# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_addr.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_addr.c`
- Purpose: large matrix test for cgroup `sock_addr` hooks across bind/connect/sendmsg/recvmsg/getsockname/getpeername, IPv4/IPv6/Unix, user syscalls, and synthetic kernel-call entrypoints.
- Important symbols/configuration: `struct sock_addr_test` fully describes each case; `struct sock_ops` abstracts user vs. kernel-backed operations; `BPF_SKEL_FUNCS`/`BPF_SKEL_FUNCS_RAW` macros generate loader/attacher pairs for many skeletons; `tests[]` is the core manifest.
- Dependencies: many generated skeleton headers, `sock_addr_kern.skel.h`, `network_helpers.h`, cgroup helpers, netns helpers, and libbpf attach/test-run APIs.
- Integration role: this is the top-level orchestrator for an entire family of cgroup address-rewrite programs, including verifier/load rejection and runtime address mutation checks.
- Risks: extremely broad surface area; failures can come from address construction, attach-type mismatch expectations, synthetic kernel syscall emulation, or netns/cgroup environment setup.
- Study notes: read `tests[]` first, then `test_bind`/`test_connect`/`test_xmsg`/`test_get*name`; `sock_addr_kern` provides fake-kernel entrypoints via `bpf_prog_test_run_opts()` instead of real kernel internals.
