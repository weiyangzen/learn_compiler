# Research: sources/bpf-next/sound/hda/codecs/hdmi/atihdmi.c

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/atihdmi.c`
- Purpose: AMD/ATI HDMI/DP codec driver that layers vendor-specific verbs, ELD emulation, channel-map handling, and stream setup on top of the generic HDMI codec framework.
- Important symbols:
  `get_eld_ati()` fabricates an ELD block from AMD-specific verbs because the hardware does not expose standard ELD.
  `atihdmi_pin_set_slot_channel()` / `atihdmi_pin_get_slot_channel()` implement slot remapping.
  `atihdmi_setup_stream()` adds AMD ramp-rate programming before calling `snd_hda_hdmi_setup_stream()`.
  `atihdmi_probe()` wires vendor ops into `struct hdmi_spec`, adjusts converter caps, and initializes DRM audio-component integration.
- Configuration/hardware split: `is_amdhdmi_rev3_or_later()` and `has_amd_full_remap_support()` gate behavior. Pre-rev3 hardware only supports paired channel remap; rev3+ enables full per-channel remap and sink metadata retrieval.
- Dependencies: relies on shared HDMI infrastructure from `hdmi_local.h`/generic HDMI helpers, HDA codec verb I/O, channel-map helpers (`snd_hdac_*`), unaligned little-endian stores, and DRM audio component callbacks.
- Integration role: vendor-specific `hda_codec_ops` delegates most lifecycle hooks to generic HDMI implementations while overriding pin ELD/infoframe/HBR/stream/chmap behavior. It also exposes fixed pin-to-port mappings for GPU audio component binding.
- Risks:
  ELD is synthetic and depends on a sequence of proprietary verbs, so partial/invalid sink info can silently degrade capability reporting;
  paired remap mode on older hardware imposes unusual validation constraints and silent companion-slot behavior;
  hardcoded pin/port mapping (`pin_nid / 2 - 1`) assumes AMD widget numbering conventions.
- Study notes: compare `atihdmi_probe()` against the generic HDMI probe path to see exactly what AMD overrides; `get_eld_ati()` is the key function for capability reporting, and the paired-remap helpers explain legacy channel-map quirks.
