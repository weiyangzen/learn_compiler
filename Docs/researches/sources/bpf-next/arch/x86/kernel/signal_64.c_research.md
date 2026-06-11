# Research: sources/bpf-next/arch/x86/kernel/signal_64.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/signal_64.c`
- Purpose: 64-bit and x32 signal frame setup/restore, including SS fixups for old userspace/CRIU behavior and shadow-stack integration.
- Important symbols/config: `force_valid_ss()`, `restore_sigcontext()`, `x64_setup_rt_frame()`, `SYSCALL_DEFINE0(rt_sigreturn)`, x32-specific `x32_setup_rt_frame()` / `x32_rt_sigreturn()`; `frame_uc_flags()` sets `UC_FP_XSTATE`, `UC_SIGCONTEXT_SS`, `UC_STRICT_RESTORE_SS`.
- Dependencies: common signal frame placement, FPU restore/save, shadow-stack hooks, x32 compat siginfo conversion, segment loading for x32.
- Integration role: implements the native 64-bit signal ABI and x32 variant, including restorer handling and siginfo/ucontext population.
- Risks/study notes: x86-64 requires `SA_RESTORER`; shadow-stack setup/restore failure converts signal delivery/return into bad-frame behavior; SS restoration intentionally relaxes strictness for compatibility unless `UC_STRICT_RESTORE_SS` is set; ABI layout is guarded by `static_assert`s.
