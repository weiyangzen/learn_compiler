# Research: sources/bpf-next/arch/arm/kernel/sleep.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/sleep.S`
- Purpose: low-level suspend/resume assembly saving CPU state, hashing MPIDRs to per-CPU save slots, and restoring MMU/stack state on resume.
- Important symbols/config: macro `compute_mpidr_hash`, `__cpu_suspend`, `cpu_suspend_abort`, `cpu_resume_mmu`, `cpu_resume`, `sleep_save_sp`; `CONFIG_VMAP_STACK`, `CONFIG_ARM_VIRT_EXT`, `CONFIG_MCPM`, `CONFIG_MMU`.
- Dependencies: processor sleep-state sizing, `__cpu_suspend_save()` in C, `cpu_do_resume`, overflow stack pointer, hyp stub installation, cache/MMU helpers.
- Integration role: the assembly half of CPU suspend: allocates save area, calls suspend finisher, and resumes via physical save-pointer array and identity-mapped code.
- Risks: save-area format must match C and resume loads exactly; suspend paths run with unusual stack/mapping constraints; alternate ARM/Thumb return sequences differ.
- Study notes: vmap-stack kernels temporarily switch to an overflow stack before suspend to avoid vmalloc-to-phys issues in MMU-off code.
