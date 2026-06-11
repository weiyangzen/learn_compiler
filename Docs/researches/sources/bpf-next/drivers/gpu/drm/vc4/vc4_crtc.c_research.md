# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_crtc.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_crtc.c`
- **Purpose:** Implements VC4 DRM CRTC support around the PixelValve (PV), including PV timing programming, HVS channel/display-list coordination, vblank IRQs, async page flips, state duplication/reset, and platform/component binding.
- **Important symbols/config:** `CRTC_READ/WRITE` guard raw register access with `kunit_fail_current_test()`. `vc4_crtc_get_scanout_position()` derives PV scanout from HVS status plus COB/FIFO depth. `vc4_get_fifo_full_level()` encodes generation- and format-specific FIFO thresholds, including BCM2711 PV4 and VC4_GEN_4 quirks. `vc4_crtc_config_pv()` is the main timing register programmer for progressive/interlaced, DSI, HDMI, and VEC cases.
- **Dependencies:** Heavy DRM atomic/vblank helpers, VC4 HVS helpers (`vc4_hvs_atomic_*`, `vc4_hvs_stop_channel`, FIFO/frame count reads), encoder callbacks via `struct vc4_encoder`, and register field macros from `vc4_regs.h`.
- **Integration role:** This is the display pipeline midpoint: HVS composes pixels, CRTC/PV turns them into timings, encoder-specific hooks finish output enable/disable. DT match data (`bcm2835_pv*`, `bcm2711_pv*`, `bcm2712_pv*`) maps each PV instance to FIFO depth, HVS output, available channels, and legal encoder types.
- **Risks:** Many hardware-generation branches and magic timing/FIFO constants are empirical. `vc4_crtc_disable()` includes a hard `mdelay(20)` for BCM2711 stuck-pixel avoidance. Async page flip has split gen4/gen5+ cleanup paths and manual BO usecount balancing, which is easy to regress.
- **Study notes:** Follow enable/disable order first: `atomic_enable()` -> HVS enable -> encoder pre-hooks -> `vc4_crtc_config_pv()` -> `PV_CONTROL_EN` -> `PV_VCONTROL_VIDEN`; disable does the reverse and sends pending vblank events. For page flips, compare normal `drm_atomic_helper_page_flip()` with the custom fence-driven async path.
