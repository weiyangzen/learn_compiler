## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`

Purpose: GFX8-generation AMDGPU graphics IP implementation for multiple ASICs (`TOPAZ`, `TONGA`, `FIJI`, `CARRIZO`, `STONEY`, `POLARIS10/11/12`, `VEGAM`). This file owns early/late/sw/hw init, firmware loading, register programming, ring/MQD/KIQ setup, RLC integration, tiling/raster configuration, interrupt handling, soft reset, clock/power gating, and command emission helpers for gfx and compute queues.

Important symbols/configuration:
- ASIC-specific register tables dominate the front of the file: `golden_settings_*`, `*_golden_common_all`, `*_mgcg_cgcg_init`. `gfx_v8_0_init_golden_registers()` selects and programs these sequences with `amdgpu_device_program_register_sequence()`.
- Firmware contract is explicit via `MODULE_FIRMWARE(...)` declarations and `gfx_v8_0_init_microcode()`, which loads `pfp/me/ce/rlc/mec/mec2` blobs, parses `gfx_firmware_header_v1_0` and `rlc_firmware_header_v2_0`, fills `adev->gfx.*_fw_version`, and accumulates `adev->firmware.fw_size`.
- Ring and queue backends are defined by `gfx_v8_0_ring_funcs_gfx`, `gfx_v8_0_ring_funcs_compute`, and `gfx_v8_0_ring_funcs_kiq`; top-level IP behavior is exposed through `gfx_v8_0_ip_funcs`; RLC behavior through `iceland_rlc_funcs`.
- Hardware topology/setup flows are in `gfx_v8_0_gpu_early_init()`, `gfx_v8_0_tiling_mode_table_init()`, `gfx_v8_0_setup_rb()`, `gfx_v8_0_get_cu_info()`, and `gfx_v8_0_constants_init()`.
- Queue management centers on `gfx_v8_0_compute_ring_init()`, `gfx_v8_0_mec_init()`, `gfx_v8_0_mqd_init()`, `gfx_v8_0_mqd_commit()`, `gfx_v8_0_kiq_init_queue()`, `gfx_v8_0_kcq_init_queue()`, `gfx_v8_0_kiq_kcq_enable()`.
- Interrupt and fault plumbing is split across `gfx_v8_0_set_irq_funcs()`, `gfx_v8_0_eop_irq()`, `gfx_v8_0_priv_reg_irq()`, `gfx_v8_0_priv_inst_irq()`, `gfx_v8_0_cp_ecc_error_irq()`, and `gfx_v8_0_sq_irq()`.

Dependencies and integration role:
- Heavily depends on AMDGPU core abstractions from included headers: `amdgpu_ring`, `amdgpu_gfx`, `amdgpu_ucode`, IRQ APIs, BO/IB allocators, fence scheduling, and AtomBIOS helpers.
- Register-level programming depends on generated register headers such as `gfx_8_0_d.h`, `*_sh_mask.h`, `oss`, `gmc`, `bif`, `dce`, `smu`, and `ivsrcid` enums/macros.
- Integrates with RLC clear-state/save-restore infrastructure through `vi_cs_data`, `amdgpu_gfx_rlc_init_csb()`, `amdgpu_gfx_rlc_init_cpt()`, and the copied `register_list_format` / `register_restore` arrays from RLC firmware.
- Bridges gfx/compute userspace job submission to packet emission helpers like `gfx_v8_0_ring_emit_ib_*`, fence emitters, VM flushes, GDS switches, wave limiting, and context-control packets.

Risks:
- ASIC-specific behavior is encoded as large literal tables and switch trees; mismatching a chip path or firmware variant can silently misprogram hardware.
- Many flows assume exact register semantics and ordering, especially clock/power gating (`gfx_v8_0_update_*clock_gating`, `gfx_v8_0_init_pg`) and soft-reset sequences; regressions here are likely hardware-specific and hard to unit test.
- `gfx_v8_0_init_microcode()` mixes required and optional firmware fallback paths for Polaris MEC/ME/PFP/CE variants; partial-load handling is subtle, especially `mec2_fw` optionality.
- The Carrizo-only `gfx_v8_0_do_edc_gpr_workarounds()` builds raw IBs with embedded shader binaries and depends on a ready compute ring; failures here may only appear late in bring-up.
- Interrupt handling for SQ EDC data uses deferred work to access indexed registers safely; if work is already pending, diagnostics degrade to partial ISR-only logging.

Study notes:
- The cleanest top-down path is `gfx_v8_0_early_init()` -> `gfx_v8_0_sw_init()` -> `gfx_v8_0_hw_init()` -> `gfx_v8_0_cp_resume()`, then map teardown via `gfx_v8_0_hw_fini()` / `gfx_v8_0_sw_fini()`.
- For firmware/RLC understanding, study `gfx_v8_0_init_microcode()`, `gfx_v8_0_rlc_init()`, `gfx_v8_0_init_csb()`, `gfx_v8_0_init_save_restore_list()`, and `gfx_v8_0_rlc_resume()`.
- For submission semantics, compare gfx vs compute emit paths: `gfx_v8_0_ring_emit_ib_gfx()` uses CE/DE metadata and PFP behavior, while `gfx_v8_0_ring_emit_ib_compute()` handles GDS wave-ID reset and compute-only packets.
- Tiling and backend setup are almost entirely data-driven; `gfx_v8_0_tiling_mode_table_init()` and `gfx_v8_0_write_harvested_raster_configs()` are key if researching memory layout or harvested-RB support.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.h`

Purpose: minimal public header for the GFX8 implementation. It exposes the IP block descriptors and one MQD programming helper needed outside the `.c` unit.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version gfx_v8_0_ip_block;`
- `extern const struct amdgpu_ip_block_version gfx_v8_1_ip_block;`
- `int gfx_v8_0_mqd_commit(struct amdgpu_device *adev, struct vi_mqd *mqd);`

Dependencies and integration role:
- Forward-declares `struct amdgpu_device` and `struct vi_mqd` to avoid pulling larger headers into dependents.
- Serves as the link boundary for other AMDGPU code that needs to register/use the GFX8/GFX8.1 IP block or commit a prepared MQD.

Risks and study notes:
- The header intentionally exposes very little; most implementation details remain private in `gfx_v8_0.c`.
- `gfx_v8_0_mqd_commit()` is the only non-static programming primitive exported here, which suggests external code may prepare MQDs but relies on this file for final register programming semantics.
