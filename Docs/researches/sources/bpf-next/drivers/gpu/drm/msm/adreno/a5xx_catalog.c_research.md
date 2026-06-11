# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_catalog.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_catalog.c`
- **Purpose:** Static catalog for A5xx SKUs with firmware, quirks, GMEM size, zap shader name, and inactive timeout.
- **Important symbols/config:** `a5xx_gpus[]` covers A505 through A540; entries add quirk flags such as `ADRENO_QUIRK_TWO_PASS_USE_WFI`, `ADRENO_QUIRK_LMLOADKILL_DISABLE`, and `ADRENO_QUIRK_FAULT_DETECT_MASK`; A530/A540 add GPMU firmware and zap firmware.
- **Dependencies/integration:** Probe-time data consumed by adreno core and `a5xx_gpu_funcs`.
- **Risks/study notes:** Quirk bits materially alter init and fault behavior in `a5xx_gpu.c`; some low-end parts reuse A530 PM4/PFP firmware while differing heavily in runtime setup.
