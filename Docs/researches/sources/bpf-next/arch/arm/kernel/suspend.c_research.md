# Research: sources/bpf-next/arch/arm/kernel/suspend.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/suspend.c`
- Purpose: C-side CPU suspend/resume orchestration around the assembly suspend code.
- Important symbols/config: `cpu_suspend()`, `__cpu_suspend_save()`, early allocator `cpu_suspend_alloc_sp()`, external `cpu_resume_mmu`, `sleep_save_sp`; MMU and non-MMU variants.
- Dependencies: current `mm`, idmap page tables, graph tracer pause/unpause, `cpu_do_suspend()`/`cpu_do_resume()`, cache/outer-cache maintenance, MPIDR hash sizing.
- Integration role: wraps the suspend finisher call, ensures TTBR0/PAN prerequisites, restores MMU context after successful resume, and allocates the per-hash save-pointer stash used by assembly resume code.
- Risks: requires `idmap_pgd` under MMU; save-area cleaning to main memory is explicit because resume occurs with MMU off; suspend path interacts with tracing and PAN state.
- Study notes: `__cpu_suspend_save()` writes three header words first: physical idmap pgd, virtual SP, and physical resume function pointer, matching the assembly resume loader.
