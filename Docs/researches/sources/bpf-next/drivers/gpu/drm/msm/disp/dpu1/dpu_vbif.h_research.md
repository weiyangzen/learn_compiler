# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.h`
- Purpose: Public parameter structs and function prototypes for VBIF configuration.
- Important symbols: `dpu_vbif_set_ot_params`, `dpu_vbif_set_qos_params`, and the exported helpers `dpu_vbif_set_ot_limit()`, `dpu_vbif_set_qos_remap()`, `dpu_vbif_clear_errors()`, `dpu_vbif_init_memtypes()`, `dpu_debugfs_vbif_init()`.
- Dependencies/integration: Includes `dpu_kms.h`; callers supply `dpu_kms` and small value objects rather than touching `dpu_hw_vbif` directly.
- Risks: `dpu_vbif_set_memtype_params` is declared here but unused in the visible implementation, suggesting either dead API surface or implementation elsewhere.
- Study notes: The exported interface is deliberately narrow: OT, QoS, error clear, memory types, and optional debugfs only.
