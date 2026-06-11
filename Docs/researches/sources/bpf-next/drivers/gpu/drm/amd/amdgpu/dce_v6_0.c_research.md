# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c

Source group: `group-001336-f9163b0fcd40`
Grouped report: `Docs/researches/groups/group-001336-f9163b0fcd40_research.md`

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
