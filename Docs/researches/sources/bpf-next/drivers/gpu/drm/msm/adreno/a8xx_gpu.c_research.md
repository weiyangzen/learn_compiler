# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_gpu.c

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_gpu.c`
- Purpose: A8xx-specific GPU bringup, register programming, preemption integration, fault handling, recovery, LLC setup, and runtime metrics.
- Important symbols:
  - Aperture helpers (`a8xx_aperture_*`, `a8xx_write_pipe`, `a8xx_read_pipe_slice`): serialize access to pipe/slice-scoped registers.
  - `a8xx_gpu_get_slice_info`: derives active slice mask, updates chip ID/name for post-fuse slice configurations.
  - `a8xx_idle`, `a8xx_flush`: ring drain and WPTR update logic integrated with preemption.
  - Init/config blocks: `a8xx_set_hwcg`, `a8xx_set_cp_protect`, `a8xx_set_ubwc_config`, `a8xx_nonctxt_config`, `a8xx_patch_pwrup_reglist`, `a8xx_cp_init`, `hw_init`.
  - Fault/recovery path: `a8xx_fault_handler`, `a8xx_cp_hw_err_irq`, `a8xx_fault_detect_irq`, `a8xx_irq`, `a8xx_recover`.
  - Misc ops: `a8xx_llc_activate`, `a8xx_bus_clear_pending_transactions`, `a8xx_gmu_get_timestamp`, `a8xx_gpu_busy`.
- Dependencies: A6xx core/GMU helpers, MMU and GEM support, LLCC APIs, PM domains/runtime PM, device-frequency data, tracepoints, many `REG_A8XX_*` XML-generated register macros.
- Integration role: this is the per-generation `funcs` backend for A8xx hardware. It owns hardware init order, CP/SQE setup, secure-mode exit, noncontext programming, and interrupt-driven fault handling.
- Risks:
  - Heavy use of hardcoded magic register values and tables (bicubic weights, UBWC modes, protection spans).
  - `a8xx_patch_pwrup_reglist()` snapshots live register state into a GPU buffer; stale assumptions there can break IFPC/preemption restore.
  - Secure-mode fallback behavior depends on zap-shader availability and correct DT/firmware setup.
  - Runtime mutation of `chip_id`/GPU name based on slice mask is correct but non-obvious for downstream consumers.
- Study notes: the file is easiest to read in phases: aperture model, config helpers, `hw_init()`, then IRQ/recovery. The aperture lock is the central A8xx-specific concept because BR/BV/LPAC register views are multiplexed.
