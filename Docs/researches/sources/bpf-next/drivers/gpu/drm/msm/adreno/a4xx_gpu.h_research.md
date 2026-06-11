# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.h

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.h`
- **Purpose:** Declares the A4xx GPU wrapper and exported function table.
- **Important symbols/config:** `struct a4xx_gpu` extends `adreno_gpu` with `adreno_ocmem`; `to_a4xx_gpu()` provides the cast; exports `a4xx_gpu_funcs`.
- **Dependencies/integration:** Includes `adreno_gpu.h` and `a4xx.xml.h`; matches the OCMEM lifecycle in `a4xx_gpu.c`.
- **Risks/study notes:** Like A3xx, this header’s main signal is that A4xx tracks OCMEM/GMEM state in the family wrapper.
