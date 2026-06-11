# Research: sources/bpf-next/arch/arc/include/uapi/asm/bpf_perf_event.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/bpf_perf_event.h`
Defines `bpf_user_pt_regs_t` as `struct user_regs_struct`, pulling register ABI from `asm/ptrace.h`. Integration role is eBPF perf event/user-regs exposure.
