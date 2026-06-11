# Research: sources/bpf-next/arch/sparc/kernel/trampoline_64.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/trampoline_64.S`
- Purpose: sparc64 secondary CPU startup trampoline, including TLB locking, temporary trap-table takeover, hypervisor/PROM differences, and handoff to `smp_callin`.
- Important symbols: `sparc64_cpu_startup`, `spitfire/cheetah/niagara_*_startup`, `niagara_lock_tlb`, `after_lock_tlb`, `prom_entry_lock`, `tramp_stack`.
- Dependencies: chipset detection macros, PROM `call-method` TLB loaders or sun4v hypervisor mapping traps, trap-block setup helpers, per-CPU thread-info pointers, and `smp_callin`.
- Integration role: brings an AP from firmware state to fully kernel-owned execution with locked kernel mappings, initialized contexts, trap tables, and proper `%g4/%g5/%g6` semantics.
- Risks/study: this is one of the most fragile boot paths in the subset; it mixes firmware calls, live trap-table patching, temporary stacks, and architecture-dependent context register programming.
