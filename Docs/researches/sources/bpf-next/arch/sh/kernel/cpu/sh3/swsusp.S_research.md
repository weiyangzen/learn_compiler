# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/swsusp.S

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/swsusp.S`
- SH-3 hibernation suspend/resume assembly. `swsusp_arch_resume` copies restore pages from `restore_pblist` then rebuilds CPU register state via `restore_regs`; `swsusp_arch_suspend` snapshots both banked register sets before calling `swsusp_save`.
- Strong dependency on frame layout and the helpers from `entry.S` (`save_low_regs`, `save_regs`, `restore_regs`). Risk is very high because bank switching and saved-stack layout must exactly match resume expectations.
