# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.c`
- **Purpose:** Implements the Adreno A3xx runtime: ring submission, per-chip hardware init, IRQ/recovery, perf counters, OCMEM setup, and init/destruction.
- **Important symbols/config:** `A3XX_INT0_MASK` selects fault/retire IRQs; `a3xx_hw_init()` programs VBIF/RBBM/UCHE/CP protection based on exact GPU revision, loads PM4/PFP, and enables perf counters; `perfcntrs[]` exposes SP counters; `a3xx_gpu_busy()` samples busy cycles; `a3xx_gpu_init()` optionally allocates OCMEM and ICC bandwidth.
- **Dependencies/integration:** Strongly depends on `adreno_is_a305/a320/a330...` helpers, XML register definitions, OCMEM helpers, ICC interconnect APIs, and generic adreno init/recovery/state capture.
- **Risks/study notes:** The init path is revision-fragmented and hard-coded; `a3xx_irq()` is still `// TODO` beyond ack/retire, so fault decoding is minimal; only a small perf-counter set is enabled; OCMEM and ICC setup are part of functional bring-up, not optional optimizations.
