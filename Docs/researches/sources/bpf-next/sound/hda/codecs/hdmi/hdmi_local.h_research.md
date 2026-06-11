# Research: sources/bpf-next/sound/hda/codecs/hdmi/hdmi_local.h

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/hdmi_local.h`
Purpose: private interface for the HDMI codec family. It defines the per-converter/per-pin/spec state, hook table, format helper types, and exported generic/simple HDMI APIs.

Important symbols/configuration:
- `struct hdmi_spec_per_cvt`: converter capabilities and assignment state.
- `struct hdmi_spec_per_pin`: pin/device-entry state, ELD cache, muxing, delayed repoll, PCM attachment, channel map override.
- `struct hdmi_ops`: vendor override points for ELD fetch, infoframe setup, HBR, stream setup, pin/cvt fixup, silent stream.
- `struct hdmi_spec`: top-level driver state including arrays, PCM bookkeeping, audio-component binding, channel-map ops, quirk flags.
- InfoFrame layouts: `struct hdmi_audio_infoframe`, `struct dp_audio_infoframe`, `union audio_infoframe`.
- Compile-time format macros `SUPPORTED_RATES`, `SUPPORTED_MAXBPS`, `SUPPORTED_FORMATS`.

Dependencies/integration:
- Bridges generic HDMI code with ALSA HDA core, DRM audio component APIs, and simple/vendor codec drivers.
- Inline `codec_has_acomp()` depends on `CONFIG_SND_HDA_COMPONENT`.
- Macros like `get_pin()`, `get_cvt()`, `get_pcm_rec()` are used pervasively by all HDMI source files.

Risks:
- Fixed-size arrays (`pcm_rec[8]`, `cvt_nids[4]`, `chmap[8]`, `mux_nids[32]`) encode assumptions that vendor code must respect.
- A lot of behavior hangs off boolean flags in `hdmi_spec`; interactions are nontrivial and mostly implicit.
- `union audio_infoframe` uses `DECLARE_FLEX_ARRAY`, so callers must be careful to size operations consistently.

Study notes:
- This header is the best map of the HDMI subsystem’s internal model.
- Read it before `hdmi.c`; it makes the generic routing and hotplug logic easier to follow.
