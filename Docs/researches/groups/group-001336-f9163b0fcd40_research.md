## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c`

Purpose: DCE 10.x display engine implementation for AMDGPU on Tonga/Fiji. It owns display IP block lifecycle, KMS CRTC/encoder wiring, pageflips, HPD, audio/AFMT, cursor, watermark/bandwidth programming, soft-reset checks, and IRQ dispatch.

Important symbols/configuration:
- Static register-offset tables: `crtc_offsets`, `hpd_offsets`, `dig_offsets`, `interrupt_status_offsets`.
- ASIC-specific init data: `golden_settings_tonga_a11`, `golden_settings_fiji_a10`, `*_mgcg_cgcg_init`, applied by `dce_v10_0_init_golden_registers()`.
- IP block entrypoints: `dce_v10_0_ip_funcs`, exported as `dce_v10_0_ip_block` and `dce_v10_1_ip_block`.
- Display hook table: `dce_v10_0_display_funcs`; IRQ hook tables: `dce_v10_0_*_irq_funcs`.
- Core mode-setting path: `dce_v10_0_crtc_mode_fixup()` -> `dce_v10_0_pick_pll()` -> `dce_v10_0_crtc_mode_set()` -> `dce_v10_0_crtc_do_set_base()`.
- Bandwidth/watermark model: `struct dce10_wm_params` and helpers like `dce_v10_0_latency_watermark()`.

Dependencies:
- Heavy coupling to DRM/KMS (`drm_crtc`, connectors, infoframes, EDID parsing, vblank helpers).
- Heavy coupling to AtomBIOS helpers (`amdgpu_atombios_*`) for PLLs, encoder power, timings, backlight, DIG init.
- Uses AMDGPU BO pinning/tiling metadata for scanout programming.
- Uses generated register headers and `REG_SET_FIELD`/`REG_GET_FIELD` macros extensively.

Integration role:
- `early_init` installs display/audio endpoint ops and sizes the hardware (`num_crtc`, `num_hpd`, `num_dig`).
- `sw_init` registers IRQ source IDs, builds KMS mode_config, allocates CRTCs, AFMT blocks, and audio pins.
- `hw_init` applies golden registers, disables legacy VGA rendering, initializes DIG PLL state, HPD, audio, and pageflip IRQs.
- Encoder helpers bridge AtomBIOS with KMS and program DCE blocks like FMT, AFMT, DTO/ACR, AVI infoframes.

Risks:
- Support matrix is narrow in visible code: only `CHIP_FIJI` and `CHIP_TONGA` are accepted.
- Many resource counts are hard-coded (`num_crtc = 6`, `num_hpd = 6`, `num_dig = 7`, audio pins = 7); correctness depends on exact ASIC topology.
- Watermark math has implicit preconditions; helpers divide by `num_heads`, relying on callers to avoid zero-head cases.
- `dce_v10_0_crtc_do_set_base()` pins scanout BOs directly and unpins old FBs manually; pageflip/atomic lifetime bugs would be subtle here.
- AFMT setup is only triggered for HDMI in `dce_v10_0_encoder_mode_set()`, unlike older code that also handles DP audio.

Study notes:
- Good landmarks are `dce_v10_0_sw_init()`, `dce_v10_0_crtc_do_set_base()`, `dce_v10_0_program_watermarks()`, `dce_v10_0_afmt_setmode()`, and the three IRQ handlers.
- Compared with older DCE generations, this file uses newer register field helpers and cleaner per-CRTC/HPD abstraction, but still follows the same AtomBIOS-driven display pipeline.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v10_0.h`

Purpose: Minimal public header for the DCE 10.x display backend.

Important symbols/configuration:
- Exports `dce_v10_0_ip_block` and `dce_v10_1_ip_block`.
- Declares `dce_v10_0_disable_dce(struct amdgpu_device *adev)` for pre-driver or reset-time shutdown of the display engine.

Dependencies/integration:
- Assumes `struct amdgpu_device` and `struct amdgpu_ip_block_version` are defined by broader AMDGPU headers.
- Acts as the small interface boundary between generic AMDGPU code and the DCE 10 implementation file.

Risks/study notes:
- No private structs or register definitions live here; all meaningful behavior is in the `.c`.
- The header exposes two IP block versions sharing one function table, so version differentiation is done by registration metadata, not separate code paths here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c`

Purpose: DCE 6.x display engine implementation for Southern Islands-era AMDGPU hardware. It fills the same role as the DCE 10 file: lifecycle, KMS plumbing, scanout programming, HPD/audio/pageflip IRQs, cursor, PLL choice, watermarks, and suspend/resume.

Important symbols/configuration:
- Hardware topology tables: `crtc_offsets`, `hpd_offsets`, `dig_offsets`, `interrupt_status_offsets`.
- IP block table: `dce_v6_0_ip_funcs`, exported as `dce_v6_0_ip_block` and `dce_v6_4_ip_block`.
- Watermark model: `struct dce6_wm_params` and related bandwidth/latency helpers.
- ASIC routing in `dce_v6_0_get_num_crtc()` and `dce_v6_0_early_init()`:
  - Tahiti/Pitcairn/Verde: 6 CRTCs, 6 HPD, 6 DIG.
  - Oland: 2 CRTCs, 2 HPD, 2 DIG.
- Shared-line-buffer logic is explicit in `dce_v6_0_line_buffer_adjust()`: pairs of CRTCs share one LB.

Dependencies:
- Same major subsystems as DCE 10: DRM/KMS, EDID/infoframe helpers, AtomBIOS, AMDGPU BO/tiling APIs, generated register headers.
- Also includes older SI-era register packs (`sid.h`, `si_enums.h`, older `*_d.h`/`*_sh_mask.h` sets).

Integration role:
- `sw_init` registers legacy interrupt IDs directly (`i + 1`, pageflip `8..18 step 2`, HPD `42`), initializes mode_config, CRTCs, AFMT, and audio.
- `hw_init` disables VGA render, initializes DIG/dispclk, sets HPD/audio/pageflip IRQ state.
- Mode-setting path mirrors DCE 10, but line-buffer and watermark programming are older and include explicit priority counters (`PRIORITY_A_CNT`, `PRIORITY_B_CNT`).
- AFMT supports both HDMI and DP audio paths in `dce_v6_0_encoder_mode_set()` / `dce_v6_0_afmt_setmode()`.

Risks:
- `dce_v6_0_set_crtc_vline_interrupt_state()` is empty, but the IRQ type table advertises VLINE IRQ handling; that visible mismatch is a likely functional gap.
- Like DCE 10, BO pin/unpin and old-FB cleanup are manual and error-prone.
- Topology and IRQ numbers are hard-coded by ASIC family.
- Watermark/priority calculations depend on paired-CRTC LB sharing; regressions can come from mode assignment across CRTC pairs.
- `dce_v6_0_pick_pll()` reserves DP for `ATOM_PPLL0` and non-DP for `PPLL1/2`; failures can silently block modes on resource pressure.

Study notes:
- Key entrypoints: `dce_v6_0_sw_init()`, `dce_v6_0_bandwidth_update()`, `dce_v6_0_afmt_setmode()`, `dce_v6_0_crtc_do_set_base()`, and IRQ handlers.
- Compared with DCE 10, this code is more bitmask-style and less field-helper-driven, and it still contains explicit SI-era special cases like paired line buffers and DP audio enable logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v6_0.h`

Purpose: Minimal public header for the DCE 6.x backend.

Important symbols/configuration:
- Exports `dce_v6_0_ip_block` and `dce_v6_4_ip_block`.
- Declares `dce_v6_0_disable_dce(struct amdgpu_device *adev)`.

Dependencies/integration:
- Serves as the external declaration point for generic AMDGPU code that selects or shuts down the DCE 6 implementation.

Risks/study notes:
- Like the DCE 10 header, this is intentionally thin; all operational detail is in the `.c`.
- `v6_0` and `v6_4` share the same implementation entrypoints from this interface.
