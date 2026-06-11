# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gmu.h

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gmu.h`
- Purpose: shared GMU interface and state definitions for the Adreno A6xx-family driver.
- Important symbols:
  - `struct a6xx_gmu_bo`: GEM object + CPU mapping + IOVA tuple used for GMU-owned memory.
  - `struct a6xx_bcm`: static description of interconnect vote inputs.
  - `struct a6xx_gmu`: runtime GMU state, including MMIO/RSCC mappings, IRQs, clocks, PM domains, OPP-derived tables, HFI queues, BOs, status flags, and synchronization primitives.
  - Boot/idle constants: `GMU_WARM_BOOT`, `GMU_COLD_BOOT`, `GMU_IDLE_STATE_*`.
  - OOB API and enum: `enum a6xx_gmu_oob_state`, `a6xx_gmu_set_oob`, `a6xx_gmu_clear_oob`.
- Configuration details:
  - Fixed table caps: `GMU_MAX_GX_FREQS=32`, `GMU_MAX_CX_FREQS=6`, `GMU_MAX_BCMS=3`.
  - `legacy` is a behavior flag, not just a generation marker; code uses it to select older DCVS/SPTP/HFIv1 paths.
  - `status` bitfield tracks firmware-start, PDC sleep, perf-counter OOB, and secure-init state.
- Dependencies:
  - Linux completion/iopoll/interrupt/notifier infrastructure.
  - Qualcomm AOSS/QMP, DRM GPU VM, Adreno/GMU/HFI local headers.
- Integration role:
  - Defines the contract used by `a6xx_gmu.c`, `a6xx_gpu.c`, and state-dump code.
  - Inline accessors (`gmu_read/write/rmw`, `gmu_read_rscc/write_rscc`) hide the MMIO base-offset translation.
- Risks:
  - `GMU_BYTE_OFFSET` assumes register definitions are relative to GPU base, so wrong `mmio_offset` setup breaks all accesses.
  - Several arrays are fixed-size and populated dynamically from OPP/cmd-db data; truncation is possible.
- Study notes:
  - Start with `struct a6xx_gmu`; most of `a6xx_gmu.c` mutates this object.
  - The OOB enum is small but critical: boot/slumber, GPU hold-on, DCVS, and perf-counter pinning.
