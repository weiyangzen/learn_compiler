# Research: sources/bpf-next/include/uapi/asm-generic/bpf_perf_event.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/bpf_perf_event.h`
- Purpose: exports the kernel `pt_regs` shape to BPF userspace-facing APIs.
- Important symbols/config: typedefs `bpf_user_pt_regs_t` to `struct pt_regs`.
- Dependencies/integration: included by BPF/perf interfaces that need a stable symbolic register-frame type name.
- Risks/study notes: ABI depends on the architecture’s `struct pt_regs` definition reachable through `linux/ptrace.h`.
