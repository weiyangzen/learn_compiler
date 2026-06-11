# Research: sources/bpf-next/arch/hexagon/kernel/trampoline.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/trampoline.S`
Purpose: assembled signal-return trampoline template. Key items: `__rt_sigtramp_template` loads `__NR_rt_sigreturn` into `r6` and executes `trap0(#1)`. Dependencies/integration: copied into the vDSO page and referenced by signal handling/unwinders. Risks/study: only RT signal return exists; plain `sigreturn` is intentionally absent.
