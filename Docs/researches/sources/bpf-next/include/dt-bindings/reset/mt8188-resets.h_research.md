# Research: sources/bpf-next/include/dt-bindings/reset/mt8188-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8188-resets.h`
Purpose: MT8188 reset IDs for `TOPRGU`, a small `INFRA` set, and large display/video domains `VDO0` and `VDO1`. Important symbols are the many `MT8188_VDO0_RST_*` and `MT8188_VDO1_RST_*` entries representing display pipeline block resets. Dependencies/integration: DT constants for several independent reset providers on MT8188. Risks/study notes: `VDO0`/`VDO1` numbering restarts at zero per provider; many names are pipeline-internal async/merge blocks, so incorrect domain selection is the main integration hazard.
