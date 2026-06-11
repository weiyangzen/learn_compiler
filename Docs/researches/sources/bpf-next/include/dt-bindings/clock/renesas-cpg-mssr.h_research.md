# Research: sources/bpf-next/include/dt-bindings/clock/renesas-cpg-mssr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/renesas-cpg-mssr.h`
Purpose: generic selector constants for Renesas CPG/MSSR clock specifiers. Key symbols: `CPG_CORE` and `CPG_MOD`. Dependencies: none. Integration: almost every Renesas `*-cpg-mssr.h` or `*-cpg.h` relies on this to distinguish core-clock IDs from module-clock IDs in DT phandles. Risks/study: tiny but foundational ABI.
