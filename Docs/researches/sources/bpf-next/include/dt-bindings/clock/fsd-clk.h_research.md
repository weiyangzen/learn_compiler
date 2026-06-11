# Research: sources/bpf-next/include/dt-bindings/clock/fsd-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/fsd-clk.h`
Purpose: Samsung/Tesla FSD clock binding. Important symbols: top-level CMU outputs, then domain-specific IDs for `PERIC`, `FSYS0`, `FSYS1`, `IMEM`, `MFC`, and `CAM_CSI`. Dependencies/integration: used by FSD platform clock drivers and DTS. Risks/study notes: each domain has its own numbering and the names are very hardware-register oriented (`IPCLKPORT_*`); some clocks are mux outputs and others are direct gate endpoints.
