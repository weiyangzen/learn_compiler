# Research: sources/bpf-next/tools/testing/selftests/sched_ext/Makefile

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/Makefile`
Purpose: custom build system for sched_ext selftests, generating BPF objects/skeletons, building a shared `runner`, and linking all testcase objects into one host-side binary. Key configuration: derives repo/tool paths, builds host `bpftool`, resolves `VMLINUX_BTF`, composes `BPF_CFLAGS`, creates `vmlinux.h`, generates `.bpf.skel.h` and `.subskel.h`, and enumerates `auto-test-targets`. Dependencies/integration: depends on libbpf, bpftool, Clang BPF backend, kernel BTF, sched_ext tool headers, and `lib.mk` with `OVERRIDE_TARGETS := 1`. Risks/study notes: highly toolchain-sensitive; the repeated `bpftool gen object` plus `diff` suggests link-idempotence validation, and only one host-wide scheduler can be active so all tests funnel through `runner`.
