# Research: sources/bpf-next/include/dt-bindings/clock/google,gs101.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/google,gs101.h`
Purpose: very large GS101 multi-CMU clock binding. Important symbols: top shared PLLs, top mux/div/gate distribution, and many per-domain sections (`APM`, `DPU`, `HSI0`, `HSI2`, `MISC`, `PERIC0`, `PERIC1`, plus top-level routes). Dependencies/integration: used by GS101 clock-controller nodes and DTS consumers; the file encodes both global top distribution and local domain internals. Risks/study notes: topology is deep and mixed with QoS/SMMU/interconnect gates, many IDs are only meaningful within a specific provider, and the file exposes internal routing rather than just end-user clocks.
