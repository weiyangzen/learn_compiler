# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rv1126b-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rv1126b-cru.h`
Purpose: RV1126B reset ID list flattened from several CRUs (`TOPCRU`, `BUSCRU`, `PERICRU`, `CORECRU`, `PMUCRU`, `PMU1CRU`, `DDRCRU`, `SUBDDRCRU`, `VICRU`, `VEPUCRU`, `NPUCRU`, `VDOCRU`, `VCPCRU`). Important symbols follow Rockchip `SRST_*` patterns and preserve reset-bank provenance in comments. Dependencies/integration: DT constants for a multi-provider-internals, single-binding-visible reset space. Risks/study notes: this file is new and wide; comments naming source CRU/registers are essential because the numeric enumeration alone loses structural locality.
