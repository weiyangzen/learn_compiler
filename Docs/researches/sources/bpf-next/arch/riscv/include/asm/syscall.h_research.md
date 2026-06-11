# Research: sources/bpf-next/arch/riscv/include/asm/syscall.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/syscall.h`
Arch syscall register ABI helpers and dispatch shim. It defines getters/setters for syscall nr, args, return/error, `syscall_handler()` choosing compat vs native tables based on `SR_UXL`, and declares RISC-V-specific syscalls like `flush_icache` and `hwprobe`. Integration role is ptrace/seccomp/audit/syscall-entry glue; risk is that compat detection is tied directly to saved status bits.
