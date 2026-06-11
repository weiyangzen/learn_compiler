# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.h

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.h`
- **Purpose:** Declares the A3xx GPU wrapper and exported function table.
- **Important symbols/config:** `struct a3xx_gpu` extends `adreno_gpu` with `struct adreno_ocmem ocmem`; `to_a3xx_gpu()` is the downcast helper; exports `a3xx_gpu_funcs`.
- **Dependencies/integration:** Includes `adreno_gpu.h` and `a3xx.xml.h`; the OCMEM field matches the allocation/cleanup paths in `a3xx_gpu.c`.
- **Risks/study notes:** This header mainly documents that A3xx may source GMEM from OCMEM; actual OCMEM policy is revision-specific in the `.c` file.
