# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu.h

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu.h`
- Purpose: shared runtime/data-model header for the A6xx-family GPU driver, including device info, preemption ABI, GMU embedding, and exported helpers.
- Important symbols:
  - `struct a6xx_info`: per-SKU static data from the device table, including HWCG/protect reglists, IFPC/preemption restore lists, GBIF CX init values, FIFO threshold, BCM table, and GMU-specific knobs.
  - `struct a6xx_gpu`: main runtime object embedding `struct adreno_gpu`, preemption buffers, GMU state, shadow RPTR storage, LLC handles, and ring/preemption state.
  - `struct cpu_gpu_lock`: firmware-consumed shared layout for power-up register restore with split static/dynamic list lengths.
  - Preemption ABI: `enum a6xx_preempt_state`, `struct a6xx_preempt_record`, `PREEMPT_RECORD_SIZE`, `A6XX_PREEMPT_RECORD_MAGIC`.
  - Helper macros: `shadowptr`, `A6XX_PROTECT_*`, `a6xx_in_preempt`, LLC read/write helpers.
- Dependencies:
  - Pulls in Adreno core headers, XML enum/register headers, and `a6xx_gmu.h`.
- Integration role:
  - Common type/prototype hub for `a6xx_gpu.c`, preemption code, GMU code, and GPU-state capture.
  - Encodes CPU<->firmware/hardware shared layouts, so changes here are ABI-sensitive inside the driver stack.
- Risks:
  - Several structs are effectively binary interfaces with firmware/microcode; field order and sizes matter.
  - `a6xx_has_gbif` is a simple generation special-case and will need maintenance as variants change.
  - Large runtime object combines unrelated concerns, so lifecycle bugs can cross PM, GMU, and preemption state.
- Study notes:
  - Distinguish `a6xx_info` static SKU description from `a6xx_gpu` mutable runtime state.
  - The preemption record comments are unusually detailed and worth reading before touching submit/preemption paths.
