# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gmu.c

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gmu.c`
- Purpose: implements GMU lifecycle for A6xx/A7xx/A8xx Adreno GPUs: firmware load/start, IRQ handling, OOB handshakes, RPMh/PDC programming, frequency and bandwidth votes, runtime resume/stop, and memory/IRQ/resource setup.
- Important symbols:
  - Fault/IRQ path: `a6xx_gmu_fault`, `a6xx_gmu_irq`, `a6xx_hfi_irq`.
  - Power-state probes: `a6xx_gmu_sptprac_is_on`, `a6xx_gmu_gx_is_on`, `a7xx_gmu_gx_is_on`, `a8xx_gmu_gx_is_on`.
  - DVFS: `a6xx_gmu_set_freq`, `a6xx_gmu_get_freq`, `a6xx_gmu_set_initial_freq`, `a6xx_gmu_set_initial_bw`.
  - OOB protocol: `a6xx_gmu_oob_bits`, `a6xx_gmu_set_oob`, `a6xx_gmu_clear_oob`.
  - Boot/shutdown: `a6xx_gmu_fw_load`, `a6xx_gmu_fw_start`, `a6xx_gmu_resume`, `a6xx_gmu_shutdown`, `a6xx_gmu_force_off`, `a6xx_gmu_stop`.
  - Resource setup: `a6xx_gmu_memory_alloc/probe/free`, `a6xx_gmu_pwrlevels_probe`, `a6xx_gmu_rpmh_votes_init`, `a6xx_gmu_init`, `a6xx_gmu_wrapper_init`, `a6xx_gmu_remove`.
- Configuration/model:
  - Heavy split between `legacy` GMU flow and newer HFI/RPMh flow.
  - Multiple family-specific branches (`a630/a640/a650/a660/a7xx/a8xx`) change register choices, firmware memory layout, RSCC offsets, warm-boot behavior, and bandwidth voting.
  - OPP tables are used twice: GMU OPPs for CX/GMU clocks and GPU OPPs for GX frequency plus optional bandwidth metadata.
- Dependencies:
  - Linux PM/runtime PM, OPP/devfreq support, clk APIs, IRQs, device links and PM domains.
  - Qualcomm-specific interfaces: `cmd_db_read_aux_data`, `qmp`, `qcom_scm_gpu_init_regs`, RPMh/PDC/RSCC resources.
  - Local integration points: HFI helpers from `a6xx_hfi.*`, GEM/IOMMU helpers, Adreno family predicates, GMU register XML headers.
- Integration role:
  - This is the power/firmware backend used by `a6xx_gpu.c` PM hooks and HW init.
  - It owns the GMU-side VM/BOs (`hfi`, `log`, `debug`, `icache`, `dcache`, `dummy`) and provides the status queried by state-dump code.
- Risks:
  - Error propagation is uneven: `a6xx_sptprac_enable` logs poll failures but always returns `0`; `a6xx_gmu_pwrlevels_probe` is called in init without checking its return value.
  - Firmware/boot logic relies on hard-coded memory windows and fixed IOVAs; family mismatches will fail late.
  - OOB protocol correctness depends on `gmu->lock`; misuse can race power collapse.
  - Warm boot is explicitly unsupported on newer non-legacy A6xx paths, implying cache-backed state must be rebuilt.
- Study notes:
  - Read this in layers: OOB handshake, firmware boot, RPMh vote generation, then runtime PM.
  - `GMU_STATUS_*` bits are central for understanding sleep/wake sequencing.
  - `a6xx_gmu_rpmh_votes_init` and related helpers are the clearest place to study how OPP metadata becomes hardware votes.
