# Research: sources/bpf-next/arch/mips/loongson64/sleeper.S

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/sleeper.S`
Purpose: LEFI firmware sleep trampoline in assembly. `loongson_lefi_sleep` saves suspend context (`SUSPEND_SAVE`), calls firmware with wake label and stack pointer, then reinitializes SMP state and restores registers on resume. Study note: this is the lowest-level resume ABI boundary for LEFI suspend.
