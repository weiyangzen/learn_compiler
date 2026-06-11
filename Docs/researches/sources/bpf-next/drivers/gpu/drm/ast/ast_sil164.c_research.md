# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_sil164.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_sil164.c`
- Purpose: DRM encoder/connector setup for AST systems using a SIL164-style TMDS/DVI output path.
- Important symbols: `ast_sil164_output_init()` creates DDC, a `DRM_MODE_ENCODER_TMDS` encoder, and a `DRM_MODE_CONNECTOR_DVII` connector; helper callbacks implement EDID probing and mode fallback.
- Dependencies: DRM atomic/probe/EDID helpers, `ast_ddc_create()` from `ast_ddc.h`, AST-private connector wrapper from `ast_drv.h`.
- Integration role: plugs one physical output backend into AST’s DRM device model; DDC detection is used for both hotplug polling and mode enumeration.
- Risks: `detect_ctx()` always returns `connector_status_connected` even though it updates `physical_status` separately; fallback behavior intentionally exposes generic no-EDID modes, which may hide physical disconnects from upper layers.
- Study notes: when no monitor is detected, the code still exposes up to `4096x4096` modes and prefers `1024x768` for BMC compatibility.
