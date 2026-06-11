# Research: sources/bpf-next/sound/hda/common/bind.c

Source group: `group-004224-8271e444654e`
Grouped report: `Docs/researches/groups/group-004224-8271e444654e_research.md`

## `sources/bpf-next/sound/hda/common/bind.c`
- Purpose: shared codec-driver binding layer between the HDA bus/core and individual codec drivers.
- Important symbols: `hda_codec_match()` matches a codec against a driver’s `hda_device_id` table, honoring `probe_id` overrides. `hda_codec_driver_probe()` runs naming, regmap init, module refcounting, vendor `ops->probe`, then generic PCM/control build and card registration.
- Binding flow: `snd_hda_codec_configure()` is the main entry point. It registers the `hdac` device if needed, tries normal module binding (`codec_bind_module()`), and falls back to generic HDMI or generic parser binding through `codec_bind_generic()` when no vendor-specific driver claims the codec.
- Event/shutdown integration: unsolicited events are funneled through `hda_codec_unsol_event()` with shutdown/suspend guards. Remove/shutdown paths disconnect PCMs/jacks, wait for PCM refs to drain, call vendor `remove`, and clean unbind state.
- Generic/HDMI detection: `is_likely_hdmi_codec()` heuristically treats all-digital-output codecs as HDMI/DP candidates if HDMI codec support is built. `is_generic_config(codec)` honors explicit `modelname=="generic"`.
- Dependencies/integration: this file is the glue that the codec drivers in `sigmatel.c` and `via.c` plug into via `struct hda_codec_driver` and `struct hda_codec_ops`. It also depends on bus-level module autoloading and optional external ops (`ext_ops->hdev_attach/detach`).
- Risks/study notes: probe fallback order matters for end-user behavior; forcing `generic` or using `probe_id` changes the matched driver. Registration timing is intentionally deferred until bus/card probing completes, so race-sensitive bugs around control/PCM exposure often start here.
