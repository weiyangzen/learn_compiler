# Research: sources/bpf-next/arch/arm/mm/l2c-l2x0-resume.S

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/l2c-l2x0-resume.S`
Purpose: secure-world early-resume assembly routine for restoring L2C-310 controller state before full CPU state restore. Important symbols/config: entrypoint `l2c310_early_resume`, relocation through local literal `1:`, saved-register block `l2x0_saved_regs`, revision checks against `L310_CACHE_ID_RTL_R2P0/R3P0`, and register restores for aux/tag/data latency, filter, prefetch, power, then enable. Integration/risk/study notes: this is binary-tooling/firmware-adjacent code with hard register ABI assumptions; key risks are revision-specific register availability and the requirement from the comment that it only runs in secure world.
