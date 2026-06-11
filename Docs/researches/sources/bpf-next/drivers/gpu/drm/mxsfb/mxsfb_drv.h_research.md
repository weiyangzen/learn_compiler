# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_drv.h

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_drv.h`
- Purpose: Shared declarations and private state for legacy MXSFB generations.
- Important symbols/config: `struct mxsfb_devdata` carries per-IP register offsets and feature flags; `struct mxsfb_drm_private` stores MMIO, clocks, IRQ, DRM core objects, one primary and optional overlay plane, CRTC, encoder, connector/bridge pointers, and CRC capture state.
- Dependencies/integration: Defines the state contract between `mxsfb_drv.c` and `mxsfb_kms.c`; feature flags gate runtime behavior like overlay plane exposure and CRC ops.
- Risks/study notes: The presence of connector and bridge pointers reflects older bridge integration patterns; any extension must preserve generation-dependent register offset use through `devdata`.
