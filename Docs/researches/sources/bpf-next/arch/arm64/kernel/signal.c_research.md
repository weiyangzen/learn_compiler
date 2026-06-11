# Research: sources/bpf-next/arch/arm64/kernel/signal.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/signal.c`
Purpose: native AArch64 signal delivery and return, including extensible signal-frame layout and save/restore for FPSIMD, SVE/SME/ZA/ZT, TPIDR2, FPMR, POE, GCS, ESR, altstack, and restartable syscalls. Key symbols: `rt_sigframe`, `rt_sigframe_user_layout`, `user_access_state`, `setup_sigframe_layout()`, `setup_rt_frame()`, `restore_sigframe()`, `rt_sigreturn`, `gcs_signal_entry()/gcs_restore_signal()`, and `arch_do_signal_or_restart()`. Dependencies: ptrace register validation, FPSIMD/SVE/SME/GCS/POE helpers, ucontext ABI structs, vdso sigtramp, and syscall restart logic. Integration: this file is the user/kernel ABI boundary for arm64 signal frames and must stay aligned with regset/state-management code elsewhere. Risks/study notes: frame parsing is strict about alignment, uniqueness, and `extra_context` chaining; POE and GCS make signal setup/restoration depend on temporarily normalizing user-access and shadow-stack state.
