# Research: sources/bpf-next/arch/arm/include/asm/system_misc.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/system_misc.h`
Purpose: assorted CPU/system-control declarations, including idle and branch-predictor hardening. Key symbols/config: `cpu_init()`, `soft_restart()`, `arm_pm_idle`, per-CPU `harden_branch_predictor_fn`, `harden_branch_predictor()`, and `user_debug` flags. Dependencies/integration: used by reboot/idle/trap/debug paths. Risks/study notes: predictor hardening uses per-CPU function pointers, so initialization ordering matters.
