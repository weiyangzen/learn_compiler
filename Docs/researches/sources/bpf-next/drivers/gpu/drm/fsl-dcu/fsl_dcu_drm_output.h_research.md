# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_output.h

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_output.h`
Purpose: minimal connector/output interface for the FSL DCU path. Important symbols: `struct fsl_dcu_drm_connector` (`drm_connector`, encoder pointer, panel pointer), `to_fsl_dcu_connector()`, and factory prototypes for encoder/output creation. Dependencies/integration: shared between KMS core and RGB/panel hookup code; study note: this layer is panel-centric and keeps connector private state very small.
