# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu.c

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu.c`
- Purpose: main Adreno A6xx/A7xx/A8xx GPU implementation: command submission, HW init, PM hooks, interrupt handling, recovery, microcode loading, LLC setup, VM creation, and function-table registration.
- Important symbols:
  - Submission and ring handling: `a6xx_submit`, `a7xx_submit`, `a6xx_flush`, `a6xx_set_pagetable`, `update_shadow_rptr`.
  - Safe register programming: `fenced_write`, `a6xx_fenced_write`.
  - HW bring-up: `hw_init`, `a6xx_hw_init`, `a6xx_cp_init`, `a7xx_cp_init`, `a6xx_set_hwcg`, `a6xx_set_ubwc_config`, `a6xx_set_cp_protect`.
  - Firmware/microcode: `a6xx_ucode_check_version`, `a6xx_ucode_load`, `a6xx_zap_shader_init`.
  - Fault/recovery/IRQ: `a6xx_irq`, `a6xx_fault_handler`, `a6xx_recover`, `a6xx_fault_detect_irq`, `a7xx_sw_fuse_violation_irq`.
  - Power/LLC: `a6xx_gmu_pm_resume/suspend`, `a6xx_pm_resume/suspend`, `a6xx_llc_activate/deactivate`, `a7xx_llc_activate`, `a8xx_llc_activate`.
  - Construction: `a6xx_gpu_init` and the `a6xx_gpu_funcs` / `a6xx_gmuwrapper_funcs` / `a7xx_gpu_funcs` / `a8xx_gpu_funcs` tables.
- Dependencies:
  - GMU layer for timestamps, power, frequency, OOB keepalive, and resume/suspend.
  - MMU/GEM/devfreq/LLCC/Zap-shader/OPP infrastructure.
  - Extensive XML register headers and Adreno family helpers.
- Integration role:
  - This is the top-level GPU backend that plugs into the common Adreno/MSM DRM stack via `adreno_gpu_funcs`.
  - It chooses different PM paths for full GMU vs GMU-wrapper hardware and different submit paths for pre-7xx vs 7xx+ hardware.
- Risks:
  - Very branch-heavy by GPU family; subtle per-generation register differences are spread across init, submit, recovery, and LLC code.
  - `a6xx_pm_resume` drops the OPP reference with `dev_pm_opp_put(opp)` before passing `opp` to `dev_pm_opp_set_opp`, which is suspicious lifetime-wise.
  - Recovery forcibly manipulates runtime PM and `active_submits`; this path is easy to destabilize.
  - Security assumptions are encoded in microcode version checks and fuse programming; wrong firmware or SCM behavior changes correctness materially.
- Study notes:
  - The easiest split is: ring submission path, HW init path, PM/recovery path.
  - Compare `a6xx_submit` and `a7xx_submit`; the latter adds BR/BV thread coordination, markers, BV fence ordering, and preemption yield support.
  - `hw_init` is the best map of required GPU registers after power-on.
