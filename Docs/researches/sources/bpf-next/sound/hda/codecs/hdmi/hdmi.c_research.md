# Research: sources/bpf-next/sound/hda/codecs/hdmi/hdmi.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/hdmi.c`
Purpose: generic HDA HDMI/DisplayPort codec core. It discovers converters/pins, builds PCM/control surfaces, manages ELD/infoframes, handles unsolicited hotplug events, and coordinates stream setup/teardown across vendor drivers.

Important symbols/configuration:
- Module params: `static_hdmi_pcm`, `enable_acomp`, `enable_all_pins`.
- Core state transitions live around `snd_hda_hdmi_parse_codec()`, `snd_hda_hdmi_generic_build_pcms()`, `snd_hda_hdmi_generic_build_controls()`, `snd_hda_hdmi_generic_init()`, suspend/resume/remove.
- Stream/pin routing uses `hdmi_choose_cvt()`, `hdmi_pcm_open()`, `snd_hda_hdmi_generic_pcm_prepare()`, `hdmi_pcm_close()`.
- ELD/control paths: `hdmi_create_eld_ctl()`, `update_eld()`, `hdmi_present_sense_*()`.
- InfoFrame/HBR programming: `snd_hda_hdmi_setup_audio_infoframe()`, `hdmi_pin_setup_infoframe()`, `snd_hda_hdmi_setup_stream()`.

Dependencies/integration:
- Depends heavily on ALSA HDA core helpers (`snd_hda_codec_*`, jack/SPDIF/channel-map/audio-component helpers) and `hdmi_local.h` data structures/ops.
- Vendor-specific files override `spec->ops` hooks (`pin_get_eld`, `setup_stream`, `pin_cvt_fixup`, `silent_stream`).
- Exports many symbols in namespace `SND_HDA_CODEC_HDMI`, so this file is the shared ABI surface for HDMI codec modules.

Risks:
- Multi-lock flow (`pcm_lock`, per-pin `lock`, power-management guards) is intricate; ordering mistakes would be easy to introduce.
- Dynamic PCM/pin assignment and ELD-driven reattachment can race with hotplug, resume, and user-space open/close.
- Some recovery paths intentionally return success without a pin to keep playback alive; that can hide routing problems.
- Hardware quirks are embedded in generic code (`intel_hsw_fixup`, `nv_dp_workaround`, `silent_stream` handling), so regressions can cross vendors.

Study notes:
- Follow lifetime in order: alloc/probe -> parse -> init per pin -> build PCMs/controls -> open/prepare -> ELD hotplug -> close/remove.
- `struct hdmi_spec` and `struct hdmi_spec_per_pin` are the key state carriers.
- `update_eld()` is central for mapping monitor presence to PCM attachment, jack reporting, and control notification.
