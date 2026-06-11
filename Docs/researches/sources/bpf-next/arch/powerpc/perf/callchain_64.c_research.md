# Research: sources/bpf-next/arch/powerpc/perf/callchain_64.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/callchain_64.c`
Purpose: 64-bit user-space callchain walker with signal-frame unwinding.

Important symbols/configuration: `signal_frame_64` models the shared RT/non-RT 64-bit signal frame; `is_sigreturn_64_address()` checks in-frame trampolines and VDSO `sigtramp_rt64`; `sane_signal_64_frame()` validates `pinfo`/`puc` self-pointers; `perf_callchain_user_64()` walks stack frames and restarts from `uc.uc_mcontext.gp_regs` when a signal frame is recognized.

Dependencies/integration: same perf/user-read infrastructure as the 32-bit walker, but with 64-bit `ucontext`/`sigcontext` layout and VDSO64 helpers.

Risks: correct unwinding depends on exact signal-frame layout and VDSO symbol placement; the walker assumes conventional frame-chain structure (`fp[0]` next SP, `fp[2]` saved IP).

Study notes: compared with the 32-bit version, the 64-bit path is simpler because RT and non-RT share one frame shape.
