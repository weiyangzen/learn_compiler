# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.c`
This file is the internal DRM/KMS-facing API: it exports DU helpers, builds display pipelines from RPFs/BRU/BRS/UIF/WPF/LIF, applies atomic input/output/writeback state, and emits display lists for runtime reconfiguration. Key paths are `vsp1_du_pipeline_setup_rpf()`, `vsp1_du_pipeline_setup_brx()`, `vsp1_du_pipeline_configure()`, `vsp1_du_setup_lif()`, and `vsp1_du_atomic_*`; dependencies are heavy on `vsp1_pipe`, `vsp1_rwpf`, `vsp1_dl`, and entity pad ops, and visible risks include ignored return from `vsp1_du_pipeline_setup_inputs()` in `atomic_flush()` and the BRx handoff timeout path that only warns before continuing.
