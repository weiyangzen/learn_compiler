# Research: sources/bpf-next/arch/csky/include/asm/switch_to.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/switch_to.h`
Defines FPU save/restore-on-switch and the `switch_to` macro around external assembly `__switch_to`. If `CONFIG_CPU_HAS_FPU` is set, `__switch_to_fpu` copies `thread.user_fp` through ABI helpers; otherwise it is empty. It integrates directly with scheduler context switching; risk is double-saving or stale FP state if ABI/user_fp layout changes.
