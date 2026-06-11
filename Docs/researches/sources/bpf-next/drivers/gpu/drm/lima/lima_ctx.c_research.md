# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_ctx.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_ctx.c`
Purpose: per-file GPU context management. Key symbols: `lima_ctx_create()` allocates a `lima_ctx`, initializes one scheduler context per pipe, stores it in an xarray, and records creator PID/name; `lima_ctx_free/get/put`; manager init/fini. Dependencies: scheduler context helpers, `xarray`, `kref`, task metadata helpers. Integration role: backs DRM ioctls for context create/free and gives submits a pipe-specific scheduling context. Risks/study notes: error unwinding is careful; IDs are userspace-visible xarray handles. No visible VM binding here, so context is primarily scheduling/debug identity, not address-space ownership.
