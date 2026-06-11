# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.c`
- Purpose: Top-level NV04 display-engine setup/teardown, connector/encoder discovery from VBIOS DCB, suspend/resume handling, and encoder-to-connector lookup.
- Important symbols/configuration: `nv04_encoder_get_connector()`, `nv04_display_create()`, `nv04_display_init()`, `nv04_display_fini()`, `nv04_display_destroy()`. `dev->driver_features &= ~DRIVER_ATOMIC` disables atomic KMS exposure on pre-NV50.
- Dependencies/integration: Builds CRTCs and encoders by dispatching to `nv04_crtc_create`, `nv04_dac_create`, `nv04_dfp_create`, `nv04_tv_create`, `nv17_tv_create`; manages flip event object `disp->flip`; repins framebuffer/cursor BOs on resume; initializes overlay support.
- Risks: Object creation is best-effort and silently skips some failures; suspend/resume correctness depends on every CRTC/encoder `save`/`restore` implementation; teardown assumes saved pre-driver state is still restorable.
- Study notes: This file is the orchestration hub for `dispnv04`; read it first to understand how DCB entries map to connectors/encoders and where saved display state is captured.
