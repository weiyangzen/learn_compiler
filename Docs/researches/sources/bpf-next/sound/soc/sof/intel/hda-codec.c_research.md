# Research: sources/bpf-next/sound/soc/sof/intel/hda-codec.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-codec.c`
- Purpose: manages discovery, module binding, wake behavior, command I/O, and teardown of legacy HD-audio codecs behind the SOF HDA controller.
- Important symbols: module param `codec_mask`; codec probing path `hda_codec_probe_bus()`/`hda_codec_probe()`; wake helpers `hda_codec_jack_wake_enable()` and `hda_codec_jack_check()`; command I/O helpers; i915-specific helpers `hda_codec_i915_init/exit/display_power`.
- Dependencies: heavily conditional on `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC` and optionally `CONFIG_SND_HDA_CODEC_HDMI`; uses HD-audio core, i915 audio-component hooks, and SOF nocodec debug flag checks.
- Integration role: this is the bridge from the SOF HDA controller to legacy codec drivers, including dynamic module loading and command ring management.
- Risks/study notes: probe retries verb-based vendor-ID reads before instantiating codecs; many paths short-circuit under forced nocodec mode; `ret == 0` from driver attach is treated as failure to ensure codecs without bound drivers do not stay half-initialized.
