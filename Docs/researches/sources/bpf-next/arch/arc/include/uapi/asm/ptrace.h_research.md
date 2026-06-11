# Research: sources/bpf-next/arch/arc/include/uapi/asm/ptrace.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/ptrace.h`
Userspace ptrace/signal register ABI. It defines `PTRACE_GET_THREAD_AREA`, `struct user_regs_struct` with scratch/callee split and ABI-preserving padding, plus `struct user_regs_arcv2` for extra ARCv2 registers. Integration role is ptrace, gdbserver, and signal-frame compatibility. Risk: comments stress padding is ABI-frozen even if no longer useful.
