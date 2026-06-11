# Research: sources/bpf-next/drivers/gpu/drm/radeon/si.c

Source group: `group-001796-4993da402cbd`
Grouped report: `Docs/researches/groups/group-001796-4993da402cbd_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si.c`
Purpose: primary Southern Islands (`si`) Radeon ASIC implementation. This file owns chip-family-specific bring-up, firmware loading, MC/GART/VM setup, command processor and DMA startup, interrupt handling, power/clock gating, reset logic, display watermarks, tiling tables, and suspend/resume lifecycle.

Important symbols/configuration:
- `MODULE_FIRMWARE(...)` declares required firmware blobs for Tahiti/Pitcairn/Verde/Oland/Hainan, including old/new naming and special cases like `si58_mc.bin` and `banks_k_2_smc.bin`.
- Large static register tables drive hardware programming:
  - `*_golden_registers`, `*_golden_rlc_registers`, `*_mgcg_cgcg_init`, `verde_pg_init` for per-ASIC golden settings and CG/PG defaults.
  - `*_io_mc_regs` for legacy MC microcode IO debug register programming.
  - `verde_rlc_save_restore_register_list` for RLC save/restore state.
- `si_init_golden_registers()` selects those sequences by `rdev->family` and pushes them through `radeon_program_register_sequence`.
- Firmware path split is central:
  - `si_init_microcode()` loads PFP/ME/CE/RLC/MC/SMC blobs, validates “new” firmware headers with `radeon_ucode_validate()`, and rejects mixed old/new sets.
  - `si_mc_load_microcode()`, `si_cp_load_microcode()`, `si_rlc_resume()` each have separate old/new blob parsing paths (`__be32` legacy vs structured `__le32` header-based layout).
- Display bandwidth/watermark logic is fully local:
  - `dce6_*` helpers compute DRAM/display bandwidth, latency watermark, and line-buffer feasibility from mode timing and clock state.
  - `dce6_bandwidth_update()` applies line-buffer partitioning and per-CRTC watermark programming.
- GPU topology/tiling setup:
  - `si_tiling_mode_table_init()` builds GB tile mode entries based on family and `mem_row_size_in_kb`.
  - `si_setup_rb()` and `si_setup_spi()` derive enabled RB/CU masks from hardware disable registers.
  - `si_gpu_init()` fills `rdev->config.si.*`, programs `GB_ADDR_CONFIG`, DMA/UVD/HDP tiling config, FIFO sizes, and active CU counts.
- VM and ring safety:
  - `si_ib_parse()` rejects packet0 and dispatches PM4 validation through `si_vm_packet3_*_check()`.
  - `si_vm_reg_valid()` whitelists which registers indirect buffers may access.
  - `si_vm_flush()` emits PM4 to switch page tables and invalidate VM contexts.
- Lifecycle entrypoints:
  - `si_init()`, `si_startup()`, `si_resume()`, `si_suspend()`, `si_fini()`.
  - `si_asic_reset()` chooses soft reset or PCI config reset via `si_gpu_check_soft_reset()` and `si_gpu_pci_config_reset()`.

Dependencies/integration role:
- Depends heavily on Radeon core helpers/macros from `radeon.h`, `radeon_asic.h`, `r600.h`, `evergreen.h`, `sid.h`, plus DRM/KMS and Linux firmware/PCI infrastructure.
- Integrates auxiliary engines exposed elsewhere: UVD (`uvd_v*`), VCE (`vce_v1_0_*`), RLC helpers (`sumo_rlc_*`), audio (`radeon_audio_*`), PM/DPM (`radeon_pm_*`, `radeon_dpm_*`), IRQ KMS layer, fence/ring/IB/VM managers.
- Includes `si_blit_shaders.h` for `si_default_state`, used by `si_cp_start()` to preload clear context state.
- Acts as the hub that sequences lower-level blocks: MC before GART, GART before GPU init, RLC/IRQ/rings before CP/DMA/UVD/VCE resume.

Risks:
- Firmware handling is fragile: success requires consistent blob family, correct size/header format, and no partial migration between old/new firmware naming/layouts.
- Many tables are raw magic numbers; incorrect edits can silently break specific ASIC revisions or power states.
- Reset and CG/PG ordering matters. Functions such as `si_gpu_soft_reset()`, `si_rlc_stop()`, `si_update_cg()`, and `si_init_pg()` assume specific disable/enable sequences.
- VM parser security boundary is manual and whitelist-based; mistakes in `si_vm_reg_valid()` or packet checks could expose unsafe register access from IBs.
- Some logic branches on PCI revision/device IDs and memory configuration registers; regression testing needs exact hardware coverage.

Study notes:
- Read in this order: `si_init()` -> `si_startup()` -> `si_gpu_init()`/`si_mc_program()`/`si_cp_resume()` to understand boot flow.
- For firmware, trace `si_init_microcode()` first, then per-engine loaders.
- For display behavior, follow `dce6_bandwidth_update()` and the `dce6_*` math helpers as one subsystem.
- For recovery/debug, focus on `si_gpu_check_soft_reset()`, `si_irq_process()`, and `si_vm_decode_fault()`.
