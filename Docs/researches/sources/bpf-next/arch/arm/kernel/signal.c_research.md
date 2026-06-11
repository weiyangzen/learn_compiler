# Research: sources/bpf-next/arch/arm/kernel/signal.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/signal.c`
- Purpose: ARM signal delivery/return implementation, including sigframe layout, optional iWMMXt/VFP context save/restore, restartable syscall fixups, and randomized signal-return trampoline page support.
- Important symbols/config: `sys_sigreturn()`, `sys_rt_sigreturn()`, `setup_sigframe()`, `setup_return()`, `handle_signal()`, `do_signal()`, `do_work_pending()`, `get_signal_page()`, `signal_return_offset`; `CONFIG_IWMMXT`, `CONFIG_VFP`, `CONFIG_ARM_THUMB`, FDPIC support.
- Dependencies: user access helpers, VFP/iWMMXt helpers, `sigreturn_codes`, restart-block logic, uprobe/rseq hooks, altstack helpers.
- Integration role: builds user sigframes, restores userspace register/context state, installs per-process sigpage/vDSO return stubs, and integrates signal handling into resume-to-user work.
- Risks: many ABI-sensitive layouts and mode bits; return trampoline placement and Thumb/ARM/FDPIC variants must stay synchronized with `sigreturn_codes.S`; bad user frames become `SIGSEGV`.
- Study notes: the file ends with many `static_assert`s locking in `siginfo_t` ABI offsets, showing this path is tightly layout-dependent.
