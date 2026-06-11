# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_tv.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_tv.c`
- Purpose: integrated analog TV-out timing/programming support, including standard-specific timing tables, restart computation, PLL programming, scaler/filter setup, and CRTC/PLL adjustments for TV mode.
- Important symbols/configuration: `available_tv_modes` encodes canned PAL/NTSC timing/PLL constants; `radeon_legacy_tv_mode_set` programs the whole TV pipeline; `radeon_legacy_tv_init_restarts` derives horizontal/vertical/frame restart positions from user-adjustable `h_pos/v_pos/h_size`; `radeon_legacy_tv_adjust_crtc_reg/pll1/pll2` override generic CRTC/PLL programming for TV routing.
- Dependencies/integration/risk notes: tightly coupled to `struct radeon_encoder_tv_dac`, TV-related register fields, and the legacy CRTC/encoder paths. Many values are literal analog-tuning constants and FIFO table writes; correctness depends on exact sequencing, PLL lock polling, and standard selection from encoder state, so this code is hard to validate without hardware.
