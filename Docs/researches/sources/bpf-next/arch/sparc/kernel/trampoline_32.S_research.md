# Research: sources/bpf-next/arch/sparc/kernel/trampoline_32.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/trampoline_32.S`
- Purpose: AP boot trampolines for sun4m, sun4d, and LEON 32-bit SPARC SMP systems.
- Important symbols: `sun4m_cpu_startup`, `sun4d_cpu_startup`, `leon_smp_cpu_startup`, `smp_callin`, `cpu_panic`, `smp_penguin_ctable`.
- Dependencies: trap bases, `current_set[]`, thread-info stack layout, SRMMU setup helper `poke_srmmu`, and PROM- or hardware-provided CPU ID sources.
- Integration role: early AP code sets PSR/WIM/TBR, establishes temporary stack/current pointer, initializes MMU/cache state, then jumps into C SMP bring-up.
- Risks/study: code runs before normal kernel invariants exist; CPU ID derivation differs by platform (trapbase slot, bootbus register, LEON ASR17), so debugging AP boot requires matching the correct path.
