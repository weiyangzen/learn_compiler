# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.c`
- Purpose: generic CRTC/head orchestration: atomic validation, state duplication/reset, flush helpers, vblank/CRC hookup, and head object creation with base/overlay/cursor planes.
- Important symbols: `nv50_head_flush_clr/set/set_wndw()` dispatch through `nv50_head_func`; `nv50_head_atomic_check()` computes mode/view/dither/procamp/LUT/core/cursor changes and sets `lock_core`; `nv50_head_create()` chooses legacy or newer plane model based on display class, creates window planes, enables color management, allocates LUT storage, and binds a vblank event. Dependencies: CRC subsystem, LUT subsystem, connector properties, DRM atomic helpers, `disp->core->func->head`. Risk/study note: this is the state-reduction layer where connector/head/window state converge before hardware-specific push methods run.
