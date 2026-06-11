# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi.c

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi.c`
- Purpose: main VC4/VC5/VC6 HDMI bridge/connector driver. It binds platform resources, exposes a DRM HDMI connector/encoder, manages hotplug, mode validation, infoframes, scrambler/SCDC, audio over MAI, optional CEC, runtime PM, and per-SoC variant behavior.
- Important symbols/configuration:
  - Variant split is driven by `struct vc4_hdmi_variant` instances at the end of the file (`bcm2835_variant`, `bcm2711_hdmi{0,1}_variant`, `bcm2712_hdmi{0,1}_variant`).
  - Scrambling path: `vc4_hdmi_supports_scrambling()`, `vc4_hdmi_mode_needs_scrambling()`, `vc4_hdmi_enable_scrambling()`, `vc4_hdmi_disable_scrambling()`, delayed poll worker `vc4_hdmi_scrambling_wq()`.
  - Modeset lifecycle is staged through encoder hooks: `pre_crtc_configure`, `pre_crtc_enable`, `post_crtc_enable`, `post_crtc_disable`, `post_crtc_powerdown`.
  - Infoframe packet RAM helpers: `vc4_hdmi_stop_packet()`, `vc4_hdmi_clear_infoframe()`, `vc4_hdmi_write_infoframe()`, then typed wrappers for AVI/vendor/audio/HDR/SPD.
  - Audio path uses DRM HDMI audio helper callbacks plus ASoC glue: `vc4_hdmi_audio_startup/prepare/shutdown`, `vc4_hdmi_audio_init()`.
  - CEC path is under `CONFIG_DRM_VC4_HDMI_CEC`, with IRQ handlers and `drmm_connector_hdmi_cec_register()`.
- Dependencies:
  - DRM HDMI helpers (`drm_atomic_helper_connector_hdmi_*`, `drm_scdc_*`, `drm_connector_hdmi_audio_init`, `drmm_connector_hdmi_init`, CEC helpers).
  - Linux PM/clk/reset/gpio/of/i2c subsystems.
  - ASoC + DMAEngine PCM for HDMI audio.
  - Register access and variant register maps from `vc4_hdmi_regs.h`; PHY callbacks from `vc4_hdmi_phy.c`; broader SoC state from `vc4_drv.h` / HVS feature flags.
- Integration role:
  - Sits between KMS atomic state and hardware programming. Connector state changes are copied into `vc4_hdmi` (`saved_adjusted_mode`, `output_bpc`, `output_format`) so non-KMS paths like ALSA/CEC can safely consult current output settings.
  - Consults `vc4->hvs` feature flags (`vc5_hdmi_enable_hdmi_20`, `vc5_hdmi_enable_4096by2160`) to reject clocks or warn about config.txt prerequisites.
  - Runtime PM resume resets hardware and re-primes clocks/CEC; bind path powers the block early enough for reset/CEC/audio setup.
- Risks:
  - Locking is subtle: both `hw_lock` and `mutex` are used, and some hotplug/CEC paths intentionally avoid `mutex` because of reentrancy concerns.
  - Many register writes assume runtime PM is active and `drm_dev_enter()` succeeds; misuse outside these guards would be hazardous.
  - Variant-specific clock/rate workarounds are policy-heavy: HSM margining, Wi-Fi-avoidance clock tweak, BCM2712 post-disable special case, unsupported odd horizontal timings on BCM2711.
  - Audio/CEC lifetimes rely on cross-framework behavior and comments explicitly note imperfect cleanup ordering.
- Study notes:
  - Read in this order: variant table -> bind/init -> encoder hooks -> connector hooks -> infoframe helpers -> audio -> CEC.
  - The file is a good map of how modern DRM HDMI helper APIs are layered over SoC-specific register programming.
