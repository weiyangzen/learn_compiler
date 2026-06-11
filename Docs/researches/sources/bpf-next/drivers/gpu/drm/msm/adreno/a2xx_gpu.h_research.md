# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.h

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.h`
- **Purpose:** Declares the A2xx-specific GPU wrapper and GPUMMU entry points.
- **Important symbols/config:** `struct a2xx_gpu` extends `adreno_gpu` with `pm_enabled` and `protection_disabled`; `to_a2xx_gpu()` is the standard downcast helper; exports `a2xx_gpu_funcs`, `a2xx_gpummu_new()`, and `a2xx_gpummu_params()`.
- **Dependencies/integration:** Pulls in `adreno_gpu.h` plus `a2xx.xml.h` for register/packet definitions; the `#undef ROP_COPY/ROP_XOR` workaround suggests header namespace collisions from framebuffer headers.
- **Risks/study notes:** The header is intentionally thin; most behavior is encoded in register XML and the GPUMMU implementation. `pm_enabled` is visible here but not exercised in the provided source, so its semantics likely live elsewhere.
