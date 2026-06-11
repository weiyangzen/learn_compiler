# Research: sources/bpf-next/arch/arm64/mm/proc.S

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/proc.S`
- Purpose: low-level assembly for CPU MMU setup/resume flows, TTBR1 replacement, KPTI page-table rewriting, linear-map split synchronization, and initial `TCR/MAIR/SCTLR` programming.
- Important symbols/config: `cpu_do_suspend`, `cpu_do_resume`, `idmap_cpu_replace_ttbr1`, `idmap_kpti_install_ng_mappings`, `wait_linear_map_split_to_ptes`, and `__cpu_setup`. Configuration and feature branches cover page granule, KASLR, KASAN SW tags, MTE, `ARM64_HAS_TCR2`, LPA2, VA52, hardware AF/DBM/HAFT, and PIE/TCR2 support.
- Dependencies/integration: paired with `mmu.c` for `cpu_replace_ttbr1()`, KPTI stop-machine flows, and linear-map split coordination. It also handles system register save/restore for suspend and programs architectural translation control state before MMU enable.
- Risks/study notes: this is ABI-critical boot/runtime assembly; register conventions and barriers are part of correctness. The KPTI rewrite path temporarily remaps page-table pages and flips entries to `PTE_NG`, so study the ordering around `tlbi`, `dsb`, and `isb`.
