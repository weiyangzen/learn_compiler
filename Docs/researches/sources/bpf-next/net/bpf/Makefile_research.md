# Research: sources/bpf-next/net/bpf/Makefile

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bpf/Makefile`
- Purpose: build selection for `net/bpf` test-run support objects.
- Important configuration: `test_run.o` is built only with `CONFIG_BPF_SYSCALL`; `bpf_dummy_struct_ops.o` is added only when both `CONFIG_BPF_SYSCALL` and `CONFIG_BPF_JIT` are enabled.
- Integration role: ties user-facing `BPF_PROG_TEST_RUN` plumbing and dummy struct-ops testing support into the networking BPF subsystem.
- Risks/study notes: `bpf_dummy_struct_ops.o` being JIT-gated implies its trampoline-based tests depend on executable JIT/trampoline support and are not universally available.
