# Research: sources/bpf-next/arch/mips/kernel/signal_n32.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/signal_n32.c`
- Purpose: n32-specific realtime signal frame definition, setup, and sigreturn for the MIPS n32 ABI.
- Important symbols: `struct ucontextn32`, `struct rt_sigframe_n32`, `sysn32_rt_sigreturn()`, `setup_rt_frame_n32()`, and `struct mips_abi mips_abi_n32`.
- Configuration/ABI details: defines its own restart syscall number `__NR_N32_restart_syscall`; uses `compat_stack_t`, `compat_sigset_t`, and `compat_siginfo` even though register state uses native `struct sigcontext`.
- Dependencies/integration: reuses common helpers from `signal.c` such as `get_sigframe()`, `setup_sigcontext()`, `restore_sigcontext()`, and VDSO metadata via `vdso_image_n32`.
- Risks: mixed-width ABI is easy to misread; `uc_link` is stored as `s32`, sigmask uses conversion helpers, and return path still trusts user-controlled frame memory after `access_ok`.
- Study notes: compare with `signal_o32.c` to see the split between “compat frame + native sigcontext” versus “compat frame + compat sigcontext”.
