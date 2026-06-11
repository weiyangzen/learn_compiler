# Research: sources/bpf-next/arch/arm64/kernel/signal32.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/signal32.c`
Purpose: compat/AArch32 signal delivery and return support on arm64. Key symbols: compat frame/VFP layouts, `compat_preserve_vfp_context()`, `compat_restore_sigframe()`, `compat_setup_rt_frame()`, `compat_setup_frame()`, and `compat_setup_restart_syscall()`. Dependencies: compat sigcontext ABI, FPSIMD state packing/unpacking, VDSO sigreturn code page, and altstack helpers. Integration: provides the 32-bit userspace signal ABI parallel to native `signal.c`, translating between AArch32 register conventions and arm64 internal state. Risks/study notes: VFP save/restore has explicit endian-sensitive Q-to-D register reshaping; compat sigreturn validates only the older ABI surface and has no native SVE/SME/GCS-style extension records.
