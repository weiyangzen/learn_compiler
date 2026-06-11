# Research: sources/bpf-next/include/dt-bindings/power/r8a7742-sysc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/r8a7742-sysc.h`
Purpose: Renesas R8A7742 SYSC power-domain interrupt-bit indices. Important symbols: CA15/CA7 CPU and SCU domains, `RGX`, and `ALWAYS_ON`. Dependencies: none. Integration: DTS power-domain specifiers map directly to SYSC interrupt/status bit numbers. Risks/study: comments explicitly say the values match interrupt-bit positions, not arbitrary logical IDs.
