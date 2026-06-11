# Research: sources/bpf-next/include/dt-bindings/clock/google,gs101-acpm.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/google,gs101-acpm.h`
Purpose: GS101 ACPM-controlled DVFS clock domain IDs. Important symbols: `GS101_CLK_ACPM_DVFS_*` for memory, interconnect, CPU clusters, G3D, TPU, camera, MFC, display, and `BO`. Dependencies/integration: likely consumed by an ACPM/DVFS controller rather than ordinary peripheral clock clients. Risks/study notes: these are performance/policy domains, not traditional clock-tree leaf outputs.
