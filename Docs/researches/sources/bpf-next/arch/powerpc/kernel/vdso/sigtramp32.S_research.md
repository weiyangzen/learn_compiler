# Research: sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp32.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp32.S`
- Purpose: 32-bit signal trampoline entrypoints and DWARF unwind metadata for vDSO-based `sigreturn`/`rt_sigreturn`.
- Important symbols/config: `__kernel_sigtramp32` and `__kernel_sigtramp_rt32` perform `sc` syscalls; a large `.eh_frame` block describes saved GPR/FP/VMX state layout relative to `pt_regs`.
- Integration/risk/study notes: this is pure ABI for userspace unwinding and signal return. The unwind expressions are dense but important: they encode stack frame layouts the kernel signal path must continue to honor.
