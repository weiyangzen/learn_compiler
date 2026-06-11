# Research: sources/bpf-next/arch/nios2/include/asm/syscall.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/syscall.h`
Purpose: arch syscall register ABI helpers for tracing/audit/seccomp. Important functions expose syscall number, rollback, error/return-value encoding, argument access, and `AUDIT_ARCH_NIOS2`; it depends on `pt_regs` layout where `r2` is nr/retval and `r7` is error flag. Integration role: generic syscall instrumentation backend; risk: Nios II’s “positive errno + separate flag” convention differs from many Linux ports.
