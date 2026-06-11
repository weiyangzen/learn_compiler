# Research: sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp64.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp64.S`
- Purpose: 64-bit realtime signal trampoline and unwind metadata.
- Important symbols/config: split entrypoints `__kernel_start_sigtramp_rt64` and `__kernel_sigtramp_rt64` implement handler call/return sequencing, followed by compatibility padding and a `.eh_frame` description for 64-bit `pt_regs` and optional VMX state.
- Integration/risk/study notes: the symbol split is deliberate so glibc can identify the frame while the kernel jumps to the start label; linker script exports `VDSO_sigtramp_rt64 = __kernel_start_sigtramp_rt64`. Unwind metadata is again ABI-critical.
