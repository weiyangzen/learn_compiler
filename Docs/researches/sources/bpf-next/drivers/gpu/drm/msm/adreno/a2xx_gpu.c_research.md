# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.c`
- **Purpose:** Implements the Adreno A2xx DRM/MSM backend: command submission, hardware bring-up, MMU programming hooks, IRQ handling, hang recovery, idle polling, state capture, and object lifecycle.
- **Important symbols/config:** `a2xx_submit()` emits `CP_INDIRECT_BUFFER_PFD`, fence writeback, `CP_WAIT_FOR_IDLE`, and interrupt packets; `a2xx_hw_init()` programs MMU/VA range, interrupt masks, GMEM size, PM4/PFP microcode, and protected mode; `a2xx_me_init()` sets ME register windows and shader start addresses with A225-specific values; `a2xx_gpu_funcs` wires the family into generic `msm_gpu`/`adreno_gpu`.
- **Dependencies/integration:** Relies on generic adreno helpers (`adreno_hw_init`, `adreno_flush`, `adreno_idle`, `adreno_recover`, `adreno_gpu_init`), the custom A2xx GPUMMU (`a2xx_gpummu_*`), XML register definitions, firmware blobs in `adreno_gpu->fw[]`, and the DRM submission/ringbuffer model.
- **Risks/study notes:** Many register values are hard-coded and chip-revision-sensitive; protection support is disabled dynamically for “legacy” PM4 firmware (`ptr[1] == 0`); IRQ handling mostly logs and acks faults rather than decoding deeply; register dump lists (`a200_registers`, `a220_registers`, `a225_registers`) are ABI-relevant for debug/coredump coverage.
