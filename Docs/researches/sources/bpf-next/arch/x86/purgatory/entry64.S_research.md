# Research: sources/bpf-next/arch/x86/purgatory/entry64.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/entry64.S`
Final 64-bit handoff stub used by purgatory: loads a flat GDT, restores data segments, switches to a prebuilt stack, loads target registers from `entry64_regs`, and jumps to the target RIP. Dependencies are the purgatory-populated register block and flat-segmentation assumptions. Risk is ABI strictness: if register block contents are wrong, there is no fallback path.
