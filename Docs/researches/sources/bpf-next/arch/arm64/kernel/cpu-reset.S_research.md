# Research: sources/bpf-next/arch/arm64/kernel/cpu-reset.S

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/cpu-reset.S`
Purpose: low-level soft CPU restart entry in identity-mapped text.

Important symbols/configuration: `cpu_soft_restart(el2_switch, entry, arg0, arg1, arg2)` disables MMU via `INIT_SCTLR_EL1_MMU_OFF`, optionally issues `HVC_SOFT_RESTART`, then branches to the physical reset vector with arguments rearranged.

Dependencies/integration: depends on idmap execution, EL2 stub hypercall interface, and assembler helpers/macros.

Risks/study notes: must run with flat identity mapping and correct EL state assumptions. Misuse would jump to physical addresses with the MMU off.
