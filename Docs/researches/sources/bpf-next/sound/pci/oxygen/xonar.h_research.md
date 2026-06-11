# Research: sources/bpf-next/sound/pci/oxygen/xonar.h

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar.h`
Shared Xonar-facing interface layer on top of the Oxygen core. It defines small per-board data structs (`xonar_generic`, `xonar_hdmi`) and prototypes for output power, external-power monitoring, CS53x1 rate programming, GPIO-based control helpers, HDMI handling, and model-selection entry points. This header is the contract that keeps the many Xonar subdrivers loosely aligned.
