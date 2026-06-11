# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi.h

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi.h`
- Purpose: shared VC4 HDMI interface and state definitions for the HDMI core and PHY implementation.
- Important symbols/configuration:
  - `enum vc4_hdmi_phy_channel` models logical TMDS lanes plus clock lane.
  - `struct vc4_hdmi_variant` is the central per-SoC dispatch table: resource init, reset, CSC setup, timing programming, PHY control, channel map, hotplug detect, capabilities (`supports_hdr`, `unsupported_odd_h_timings`, `external_irq_controller`).
  - `struct vc4_hdmi_audio` embeds ASoC card/link objects and DMA metadata.
  - `struct vc4_hdmi` is the full runtime object: platform resources, register bases, clocks/reset, debugfs regsets, cross-framework synchronization, cached output state, jack/CEC/audio state, and delayed scrambling work.
- Dependencies:
  - Includes DRM connector APIs, media CEC, DMAEngine PCM, HDMI codec, ASoC, and `vc4_drv.h`.
  - PHY function prototypes are provided for implementations in `vc4_hdmi_phy.c`.
- Integration role:
  - This header is the contract between `vc4_hdmi.c`, `vc4_hdmi_phy.c`, and register helpers. The variant callback table is what makes one core driver handle BCM2835, BCM2711, and BCM2712.
- Risks:
  - `struct vc4_hdmi` layout matters: comments in `vc4_hdmi_audio_init()` depend on `audio` and `card` being at offset 0.
  - Cached fields like `saved_adjusted_mode`, `output_bpc`, `output_format`, `scdc_enabled`, `packet_ram_enabled` are only valid under `mutex`.
- Study notes:
  - Treat `vc4_hdmi_variant` as the primary abstraction boundary; most large conditionals in `vc4_hdmi.c` are reduced to callback selection here.
