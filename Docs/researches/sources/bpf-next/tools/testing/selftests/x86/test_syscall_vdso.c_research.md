# Research: sources/bpf-next/tools/testing/selftests/x86/test_syscall_vdso.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/test_syscall_vdso.c`
Purpose: 32-bit syscall ABI conformance test for vDSO `__kernel_vsyscall` versus `int $0x80`, including register preservation, flags behavior, and 64-bit-register leakage on 64-bit kernels. Important symbols: `get_syscall()` reads `AT_SYSINFO`, local `int80` stub, mixed-bitness helpers `get_regs64`, `poison_regs64`, `call64_from_32`, and `run_syscall()`. Dependencies/integration: only active on `__i386__`; uses envp auxv walk, inline asm for a 6-argument `pselect` syscall, and ptrace-based rerun under `PTRACE_SYSCALL`. Risks/study notes: R8-R15 preservation expectations differ between `int80` and fast syscall paths; the file explicitly distinguishes allowable clobbers from kernel-data-leak bugs.
