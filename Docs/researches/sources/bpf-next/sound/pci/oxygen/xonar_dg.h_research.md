# Research: sources/bpf-next/sound/pci/oxygen/xonar_dg.h

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_dg.h`
Public definitions for the DG/DGX subdriver. It contains GPIO masks, capture/output enum values, the CS4245 shadow-operation enum, and `struct dg` holding codec shadow registers plus user-selected routing/volume state. This header is the data contract between `xonar_dg.c`, `xonar_dg_mixer.c`, and `oxygen.c` when `model_xonar_dg` is selected.
