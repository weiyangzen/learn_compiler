## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3_cleaner_shader.asm`
- Purpose: hand-written GFX11 compute shader that scrubs execution state after use by zeroing VGPRs, SGPRs, and a 64KB LDS slice. Comments frame it as a Navi3 cleaner and note it is the first 64 dwords of a larger 192-dword shader.
- Important symbols/configuration: `shader main`, `asic(GFX11)`, `type(CS)`, `wave_size(32)`, plus loop labels `label_0005`, `label_001F`, `label_0023`, `label_sgpr_loop`. `S_BARRIER` is explicitly used to ensure all waves launch before any can terminate, avoiding partial SGPR cleanup.
- Dependencies/assumptions: tightly bound to AMD GFX11 ISA and compute-launch conventions. The code assumes `s0` carries a `first_wave` bit when only `COMPUTE_PGM_RSRC2.tg_size_en` is enabled, uses `m0` for indexed `movreld`, and relies on LDS/thread ID behavior from `v_mbcnt_*`.
- Integration role: this is the source form for the generated cleaner-shader binary blob in the companion header. The visible driver later exposes `PACKET3_RUN_CLEANER_SHADER`, so this shader is part of the hardware/firmware-assisted queue cleanup path.
- Risks/study notes: this file is dominated by architecture-specific magic constants (`0x58`, `0x68`, `0x3f`, `0x400`) and comment-heavy intent. Several loop counts/comments look non-obvious against the raw immediates, so any edit requires ISA-level validation, not just source review. LDS clearing is only done by the first wave in the workgroup, so correctness depends on the documented launch geometry.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_cleaner_shader.h`
- Purpose: embeds the assembled cleaner shader as a C array for driver consumption: `static const u32 gfx_11_0_3_cleaner_shader_hex[]`.
- Important symbols/configuration: the array holds raw instruction words and ends with padding/NOP-like values. There is no extra metadata here beyond array length inferred by the consumer.
- Dependencies: depends on `u32` typedef availability and on some other driver path to upload/associate this blob with the cleaner-shader mechanism. The header itself does not describe loading logic.
- Integration role: generated/binary counterpart to the `.asm` source, suitable for inclusion in kernel C code where firmware-like instruction blobs must be compiled into the driver.
- Risks/study notes: the blob is ABI-sensitive and must stay exactly in sync with the assembly source and target ISA encoding. Because it is opaque machine code, review/debugging is difficult unless cross-checked against the `.asm` file or disassembly.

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

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.h`
- Purpose: minimal public header for the GFX12 IP block implementation.
- Important symbols: `extern const struct amdgpu_ip_block_version gfx_v12_0_ip_block;` and `int gfx_v12_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req);`.
- Dependencies: relies on prior visibility of `struct amdgpu_device` and `struct amdgpu_ip_block_version`; it does not include those definitions itself.
- Integration role: gives other AMDGPU code a way to reference/register this IP block and call a GFX-index mutex helper implemented elsewhere.
- Risks/study notes: intentionally thin and order-dependent. The visible `.c` file defines `gfx_v12_0_ip_block`, but the mutex helper implementation is not shown here, so its behavior cannot be inferred from this subset alone. Also, the copyright line contains a visible typo (`dvanced`).
