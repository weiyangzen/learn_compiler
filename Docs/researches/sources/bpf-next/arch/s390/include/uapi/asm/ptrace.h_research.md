# Research: sources/bpf-next/arch/s390/include/uapi/asm/ptrace.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/ptrace.h`
Major ptrace/user-register ABI header defining register offsets, PSW masks, `psw_t`, FP regs, PER structures, `user_pt_regs`, `user_regs_struct`, many s390-specific ptrace requests, and breakpoint/syscall opcodes. It is central to debugging, signal frames, and perf/BPF integration; fixed offsets and the old/new register-structure split are the main study points.
