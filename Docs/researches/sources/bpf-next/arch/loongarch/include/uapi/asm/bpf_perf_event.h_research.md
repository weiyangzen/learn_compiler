# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/bpf_perf_event.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/bpf_perf_event.h`
- Purpose/keys: aliases `bpf_user_pt_regs_t` to `struct user_pt_regs`.
- Deps/role: BPF userspace/kernel ABI bridge for perf register contexts.
- Risks/notes: directly inherits ptrace register ABI.
