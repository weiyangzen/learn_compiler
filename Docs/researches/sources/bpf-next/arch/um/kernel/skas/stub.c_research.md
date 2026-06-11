# Research: sources/bpf-next/arch/um/kernel/skas/stub.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/stub.c`
Purpose: code that runs inside the restricted userspace stub page to execute queued mmap/munmap requests and mediate seccomp-trapped signals. Important symbols: `syscall_handler()`, `stub_syscall_handler()`, `stub_signal_interrupt()`, `stub_signal_restorer()`. Dependencies: `struct stub_data`, raw `stub_syscall*()` helpers, futex/wakeup protocol, FD-passing over `recvmsg`, and arch restore hook `stub_seccomp_restore_state()`. Integration role: this is the execution engine for UML’s cooperative userspace in seccomp mode and also the ptrace-mode syscall stub. Risks/study notes: the file explicitly documents major security weaknesses; allowed syscalls plus shared memory/FD passing let malicious guest userspace abuse the stub if seccomp filtering is not precise enough.
