# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/udisp.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/udisp.c`
Implements the top-level userspace display object. `nvkm_udisp_new()` enforces single-open semantics for the display client object and returns connector/output/head bitmasks; `nvkm_udisp_sclass()` exposes child classes in a fixed order before delegating to generation-specific `disp->func->user[]` entries. Dependencies are `conn.h`, `head.h`, `outp.h`, and NVIF display args. Integration role is small but critical: it is the root discovery surface for userspace NVIF display enumeration. Risk is low, but the fixed sclass ordering is ABI-sensitive.
