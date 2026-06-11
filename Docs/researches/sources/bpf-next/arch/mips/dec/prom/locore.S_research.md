# Research: sources/bpf-next/arch/mips/dec/prom/locore.S

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/locore.S`
Purpose: tiny early exception handler used during PMAX memory sizing. Key symbols: `genexcept_early`, global `mem_err`, CP0 `STATUS`/`EPC`, `rfe`. Dependencies/integration: copied into exception vector space by `pmax_setup_memory_region()` and signals fault occurrence by storing into `mem_err`. Risks/study: deliberately skips the faulting instruction by `EPC += 4`; this is only safe for the constrained memory-probe use case.
