# Research: sources/bpf-next/arch/arm64/kernel/sleep.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/sleep.S`
Purpose: low-level CPU suspend/resume assembly for arm64, including per-CPU context save/restore and resume re-entry from idmap text. Important symbols are `compute_mpidr_hash`, `__cpu_suspend_enter`, `cpu_resume`, and `_cpu_resume`; the hash macro derives an index from `MPIDR_EL1` plus `mpidr_hash` metadata so `sleep_save_stash` can locate the right saved `sleep_stack_data`. Dependencies are the offset macros from `asm-offsets.h`, `sleep_save_stash`, `mpidr_hash`, and external helpers such as `cpu_do_suspend`, `cpu_do_resume`, `init_kernel_el`, `__cpu_setup`, `__enable_mmu`, and `finalise_el2`. Main risks are layout coupling to `struct mpidr_hash`/`sleep_stack_data`, the requirement that hash macro input/output registers be disjoint, and correctness relying on stable per-CPU MPIDR hashing during suspend/resume.
