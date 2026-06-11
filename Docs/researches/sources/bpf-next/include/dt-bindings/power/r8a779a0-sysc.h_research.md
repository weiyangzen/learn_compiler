# Research: sources/bpf-next/include/dt-bindings/power/r8a779a0-sysc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/r8a779a0-sysc.h`
Purpose: Renesas R8A779A0 SYSC domain indices based on Power Domain Register numbers, not interrupt bits. Important symbols: hierarchical `A1E*`, `A2E*`, `A3E*`, `3DG_*`, CNN/DSP/IMP/DP/CV/CN/IR/VIP/ISP domains, and `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these PDR numbers for newer Gen4-style SYSC control. Risks/study: this header changes the numbering model versus earlier Renesas files; the comment is essential.
