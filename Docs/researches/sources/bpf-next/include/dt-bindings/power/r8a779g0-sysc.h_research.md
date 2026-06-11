# Research: sources/bpf-next/include/dt-bindings/power/r8a779g0-sysc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/r8a779g0-sysc.h`
Purpose: Renesas R8A779G0 SYSC PDR-based domain indices. Important symbols: `A1E*`, `A2E*`, `A3E0`, `A33DGA`, `A23DGB`, DSP/IMP/PSC/CV/CN/IR/VIP/ISP/DUL domains, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices for the newer SYSC layout. Risks/study: like other PDR-based headers, domain IDs are register numbers, not simple dense enums.
