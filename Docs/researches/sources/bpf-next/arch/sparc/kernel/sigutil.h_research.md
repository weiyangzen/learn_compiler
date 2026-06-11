# Research: sources/bpf-next/arch/sparc/kernel/sigutil.h

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/sigutil.h`
- Purpose: shared declarations for signal-time FPU and register-window save/restore helpers.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`.
- Dependencies/integration: used by both 32-bit and compat signal code.
- Risks/study notes: ABI is centered on `__siginfo_fpu_t` and `__siginfo_rwin_t`, so layout changes must stay synchronized with userspace-visible signal frame code.
