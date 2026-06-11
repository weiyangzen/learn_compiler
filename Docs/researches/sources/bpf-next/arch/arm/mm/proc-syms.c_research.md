# Research: sources/bpf-next/arch/arm/mm/proc-syms.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-syms.c`
- Purpose: Export glue for architecture MM/cache/TLB symbols to modules.
- Key symbols/config: Exports either concrete single-CPU/single-cache functions or aggregate tables (`processor`, `cpu_cache`, `cpu_user`, `cpu_tlb`) depending on `MULTI_*` build flags.
- Dependencies/integration: Bridges low-level assembly/C helpers into module-visible symbol space.
- Risks/study notes: Build-time topology flags materially change the ABI modules see; consumers may bind to function tables instead of direct symbols.
