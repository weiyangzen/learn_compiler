# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c

Source group: `group-001339-ef7951862fcf`
Grouped report: `Docs/researches/groups/group-001339-ef7951862fcf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`
- Purpose: main AMDGPU GFX12 IP block implementation. It owns firmware loading, RLC/IMU bring-up, GFX/compute/KIQ ring setup, MQD programming, IRQ wiring, register programming, power/clock gating, queue reset paths, and debug/IP-dump helpers.
- Important symbols/configuration:
  - Firmware declarations: `MODULE_FIRMWARE(...)` for PFP/ME/MEC/RLC/TOC images for `gc_12_0_0` and `gc_12_0_1`.
  - Core config constants: `GFX12_NUM_GFX_RINGS`, `GFX12_MEC_HPD_SIZE`, `DEFAULT_SH_MEM_CONFIG`, RLC autoload constants like `RLC_TOC_OFFSET_DWUNIT`, `RLC_TOC_UMF_SIZE_inM`, `RLC_TOC_FORMAT_API`.
  - Main function tables: `gfx_v12_0_ip_funcs`, `gfx_v12_0_ring_funcs_gfx`, `gfx_v12_0_ring_funcs_compute`, `gfx_v12_0_ring_funcs_kiq`, `gfx_v12_0_rlc_funcs`, `gfx_v12_0_gfx_funcs`.
  - Key orchestration entry points: `gfx_v12_0_early_init`, `gfx_v12_0_sw_init`, `gfx_v12_0_hw_init`, `gfx_v12_0_hw_fini`, `gfx_v12_0_cp_resume`, `gfx_v12_0_rlc_resume`.
  - Cleaner-shader integration: `adev->gfx.enable_cleaner_shader` is enabled only for specific firmware version thresholds, and ring funcs expose `.emit_cleaner_shader = gfx_v12_0_ring_emit_cleaner_shader`, which emits `PACKET3_RUN_CLEANER_SHADER`.
- Dependencies:
  - Internal AMDGPU subsystems: `amdgpu`, `amdgpu_gfx`, `amdgpu_psp`, `amdgpu_smu`, `mes_v12_0`, `mes_userqueue`, `amdgpu_userq_fence`, IMU/NBIO/GFXHUB helpers.
  - Register/macro headers: `gc_12_0_0_offset.h`, `gc_12_0_0_sh_mask.h`, `soc24_enum.h`, IRQ source headers, `clearstate_gfx12.h`, `v12_structs.h`.
  - Firmware header layouts: `gfx_firmware_header_v2_0`, `rlc_firmware_header_v2_*`, `sdma_firmware_header_v3_0`, `mes_firmware_header_v1_0`, `psp_firmware_header_v1_0`.
- Integration role:
  - Acts as the concrete `amdgpu_ip_block_version` for GFX12 (`gfx_v12_0_ip_block`), plugging this generation into the generic AMDGPU lifecycle.
  - Bridges high-level scheduler/ring abstractions to hardware packets and MMIO: queue mapping/unmapping, fence emission, IB submission, TLB invalidation, context control, VM flush, doorbells, and safe-mode transitions.
  - Implements all three firmware load paths visible here: PSP-managed, direct load, and RLC backdoor autoload via TOC parsing/copying into VRAM.
- Risks:
  - Extremely hardware-coupled code: correctness depends on register fields, firmware header versions, queue geometry, and load-type-specific sequencing.
  - Many version/feature gates are magic-number thresholds on firmware revisions; regressions can come from mismatched firmware-driver expectations.
  - Autoload logic mutates/copies packed firmware images into a BO and assumes TOC layout/size semantics; bad headers or size mismatches would be high impact.
  - Reset code advertises pipe-reset functions but `gfx_v12_pipe_reset_support()` currently hard-disables them, so recovery falls back to other mechanisms.
- Study notes:
  - Read in layers: first lifecycle (`early_init`/`sw_init`/`hw_init`), then firmware loading, then ring/MQD setup, then IRQ/reset/power paths.
  - The register list arrays (`gc_reg_list_12_0`, `gc_cp_reg_list_12`, `gc_gfx_queue_reg_list_12`) are for diagnostics/IP dump, not core programming.
  - `gfx_v12_0_sw_init` is where feature policy becomes concrete: queue counts, user queue enablement, cleaner shader enablement, IRQ registration, ring creation, and BO allocation.
