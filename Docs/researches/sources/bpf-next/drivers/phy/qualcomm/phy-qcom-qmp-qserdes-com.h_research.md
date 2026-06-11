# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com.h`
Purpose: generic/legacy COM register map with a broader, older-style namespace that includes multiple-mode aliases and reserved overlaps. Important symbols cover almost every PLL/common control, with notable alias pairs such as `LOCK_CMP1_MODE2`/`CMN_RSVD0`, `EP_CLOCK_DETECT_CTRL` sharing `0x068`, and several `MODE2` registers doubling as VCO-tune fields. Dependency/integration role: likely serves older QMP blocks or code paths that predate strict per-version headers. Risks/study notes: this header has many overlapping symbolic names for the same offsets, so understanding the active hardware mode is mandatory before using a symbol semantically.
