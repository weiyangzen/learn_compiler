# Research: sources/bpf-next/sound/hda/codecs/hdmi/intelhdmi.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/intelhdmi.c`
Purpose: Intel-specific HDMI/DP codec driver layered on top of the generic HDMI core. It adds i915 audio-component integration, Haswell+ vendor-verb fixups, pin/converter routing workarounds, and silent-stream handling.

Important symbols/configuration:
- Module param `enable_silent_stream`.
- Vendor verbs/constants: `INTEL_GET_VENDOR_VERB`, `INTEL_SET_VENDOR_VERB`, `INTEL_EN_DP12`, `INTEL_EN_ALL_PIN_CVTS`.
- Power/vendor programming: `intel_haswell_enable_all_pins()`, `intel_haswell_fixup_enable_dp12()`, `haswell_set_power_state()`.
- i915 integration: `intel_pin2port`, `intel_port2pin`, `intel_pin_eld_notify`, `register_i915_notifier`.
- Silent-stream machinery: `silent_stream_enable_i915()`, `silent_stream_set_kae()`, `i915_set_silent_stream()`.
- Routing fixups: `i915_hsw_setup_stream()`, `i915_pin_cvt_fixup()`, `intel_not_share_assigned_cvt()`.

Dependencies/integration:
- Requires `codec->bus->core.audio_component`; `alloc_intel_hdmi()` rejects probe otherwise.
- Reuses generic build/init/remove/event paths from `hdmi.c`, but overrides `setup_stream`, `pin_cvt_fixup`, suspend/resume, and power-state handling.
- Tightly coupled to i915 `drm_audio_component_audio_ops` and Intel HDA/display power management.

Risks:
- Vendor-verb sequencing around D0 transitions is hardware-critical; mistakes can cause communication failures.
- Port/pin mapping is chipset-specific and partly table-driven (`map[]` arrays for ICL/TGL families).
- Silent-stream behavior differs by platform (`SILENT_STREAM_I915` vs `SILENT_STREAM_KAE`) and affects suspend/resume semantics.
- Converter-sharing workaround rewrites other pins’ mux state, so regression risk is system-wide.

Study notes:
- The main extension pattern is “generic HDMI + Intel overrides”.
- `intel_hsw_common_init()` is the hub for modern Intel generations; older BYT/CPT flows are simpler.
