# Research: sources/bpf-next/include/dt-bindings/clock/r8a779f0-cpg-mssr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r8a779f0-cpg-mssr.h`
Purpose: core-clock IDs for R8A779F0. Key symbols: many domain-tagged divisors (`_MM`, `_RT`, `_PER`, `_HSC`, `_CC`), `SASYNC*`, `DBGSOC_HSC`, `RSW2`, `CBFUSA`. Dependencies: `renesas-cpg-mssr.h`. Integration: domain-specific clocking is encoded directly in the ABI names. Risks/study: this is one of the clearest examples of per-domain derived clock namespaces.
