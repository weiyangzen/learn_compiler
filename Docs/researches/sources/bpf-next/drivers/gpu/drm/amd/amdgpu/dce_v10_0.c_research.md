# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c

Source group: `group-001336-f9163b0fcd40`
Grouped report: `Docs/researches/groups/group-001336-f9163b0fcd40_research.md`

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
