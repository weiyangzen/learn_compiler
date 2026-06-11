# Research: sources/bpf-next/arch/arm/mm/abort-lv4t.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-lv4t.S`
Large late-abort handler for ARMv4T that reconstructs and undoes partial architectural state changes after a late data abort, including ARM and Thumb load/store, LDM/STM, push/pop, and writeback fixups. Important symbols are `v4t_late_abort`, the ARM/Thumb decode jump tables, register fixup helpers like `.data_arm_apply_r6_and_rn`, and `baddataabort` for unsupported cases. It integrates only for late-abort cores where the base register may already have been modified before fault delivery. Risks/study notes: this code is highly encoding-specific, manually decodes many legacy instruction forms, and is a prime source of subtle register/writeback bugs if instruction coverage is incomplete.
