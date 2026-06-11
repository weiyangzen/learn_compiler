# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen.c

Source group: `group-001777-39394f93286a`
Grouped report: `Docs/researches/groups/group-001777-39394f93286a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen.c`
- Purpose: core Evergreen-family Radeon DRM implementation for ASIC bring-up, display control, memory controller/GART programming, command processor and RLC microcode handling, interrupt processing, power management, PCIe tuning, and UVD setup. The visible code is the hardware-facing “glue” layer between generic Radeon subsystems and Evergreen/NI-era register programming.
- Important symbols/configuration:
  - Low-level indexed register helpers: `eg_cg_rreg/wreg`, `eg_pif_phy0/1_rreg/wreg` serialize indirect register access with `cg_idx_lock` / `pif_idx_lock`.
  - Hardware tables: `crtc_offsets`, `ni_dig_offsets`, `ni_tx_offsets`, `evergreen_dp_offsets`, `evergreen_disp_int_status`, plus many `*_golden_registers` and `*_mgcg_init` arrays. These are board/family-specific register sequences applied by `evergreen_init_golden_registers()`.
  - Display path: `dce4_program_fmt()`, `dce4_wait_for_vblank()`, `evergreen_page_flip()`, `evergreen_page_flip_pending()`, HPD helpers, line-buffer allocation, watermark math, and `evergreen_bandwidth_update()`.
  - Clocks/thermals/PM: `sumo_set_uvd_clocks()`, `evergreen_set_uvd_clocks()`, `evergreen_get_temp()`, `sumo_get_temp()`, `sumo_pm_init_profile()`, `btc_pm_init_profile()`, `evergreen_pm_misc()/prepare()/finish()`.
  - Memory and VM: `evergreen_mc_*`, `evergreen_pcie_gart_*`, `evergreen_agp_enable()`, `evergreen_get_number_of_dram_channels()`.
  - Rings/microcode: `evergreen_ring_ib_execute()`, `evergreen_cp_load_microcode()`, `evergreen_cp_resume()`, `sumo_rlc_init()/fini()`, `evergreen_rlc_resume()`.
  - Lifecycle: `evergreen_init()`, `evergreen_startup()`, `evergreen_resume()`, `evergreen_suspend()`, `evergreen_fini()`, reset helpers.
- Dependencies:
  - Heavy dependence on Radeon core infrastructure via `radeon_device`, ring/fence/IB/GART/WB helpers, PM/DPM helpers, AtomBIOS services, audio/UVD support, and register macros from included ASIC headers.
  - DRM/KMS integration through `drm_device`, `drm_crtc`, `drm_connector`, vblank/pageflip helpers, and workqueues for hotplug/audio/DP/thermal events.
  - Firmware dependencies are explicit: ME/PFP/RLC, and for DCE5+ also MC firmware.
- Integration role:
  - This file is effectively the Evergreen-family backend implementation selected by the generic Radeon driver. It translates generic driver events into register writes and firmware loads, and exposes family-specific callbacks for modesetting, reset, interrupt, VM, and PM flows.
  - The file also bridges multiple hardware generations in one place: classic Evergreen parts, Sumo/Palm fusion parts, and Northern Islands derivatives like Barts/Turks/Caicos, with many `family` branches.
- Risks:
  - Large volume of hard-coded magic register sequences and timing delays makes behavior brittle; mistakes are likely to cause hangs rather than clean failures.
  - Many code paths are family-specific and partially overlapping; regression risk is high when changing shared helpers like reset, MC stop/resume, IRQ, or watermark logic.
  - Interrupt handling mixes IH ring parsing with separate display-status register ack paths; ordering errors could lose interrupts or cause storms.
  - Watermark and line-buffer code uses fixed-point bandwidth heuristics and hard-coded bytes-per-pixel assumptions (`4`), so it is sensitive to mode/scaler assumptions.
  - Reset logic intentionally avoids some MC resets and uses staged soft/pci-config reset fallbacks; debugging failures requires correlating status registers, ring state, and display state.
- Study notes:
  - Read this file as subsystem clusters rather than top-to-bottom: register accessors/tables, display, MC/VM, CP/RLC, IRQ, lifecycle.
  - `evergreen_init()` plus `evergreen_startup()` is the main bring-up path; `evergreen_suspend()/resume()` mirror teardown/reinit.
  - `evergreen_gpu_init()` is the main 3D/graphics block configuration routine and central place for per-family capability derivation.
  - `sumo_rlc_init()` is format-heavy: it builds VRAM-resident save/restore and clear-state buffers with different layouts for pre-SI, SI, and CIK-era families visible in this code.
  - `evergreen_irq_process()` is the main event decoder; mapping `src_id` values to engine/display sources is essential for understanding runtime behavior.
