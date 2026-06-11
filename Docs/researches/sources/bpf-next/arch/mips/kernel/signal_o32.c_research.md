# Research: sources/bpf-next/arch/mips/kernel/signal_o32.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/signal_o32.c`
- Purpose: o32 compatibility signal implementation, including legacy and realtime frame layouts, setup, and sigreturn on 64-bit kernels.
- Important symbols: `struct sigframe32`, `struct ucontext32`, `struct rt_sigframe32`, `setup_sigcontext32()`, `restore_sigcontext32()`, `setup_frame_32()`, `setup_rt_frame_32()`, `sys32_sigreturn()`, `sys32_rt_sigreturn()`, and `struct mips_abi mips_abi_32`.
- ABI details: uses `struct sigcontext32` offsets in `mips_abi_32` so common FP save/restore helpers land on the correct 32-bit fields; custom restart syscall number is `__NR_O32_restart_syscall`.
- Dependencies/integration: bridges o32 user layout to common signal machinery through `protected_save_fp_context()`, `protected_restore_fp_context()`, `get_sigframe()`, compat sigset converters, compat altstack helpers, and `vdso_image_o32`.
- Risks: frame layout and register width truncation are correctness-critical; DSP register save/restore ordering must match userspace `sigcontext32`; old-style and RT paths coexist, increasing maintenance surface.
- Study notes: this is the fullest compat signal implementation; it mirrors native `signal.c` closely but swaps in compat frame and sigcontext types.
