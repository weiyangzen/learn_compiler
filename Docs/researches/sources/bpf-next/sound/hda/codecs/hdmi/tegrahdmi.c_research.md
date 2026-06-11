# Research: sources/bpf-next/sound/hda/codecs/hdmi/tegrahdmi.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/tegrahdmi.c`
Purpose: Nvidia Tegra HDMI/DP codec driver on top of generic HDMI, with extra vendor-defined scratch-register signaling so the HDMI side can track HDA stream-format changes.

Important symbols/configuration:
- Scratch/interrupt verbs: `NVIDIA_GET/SET_SCRATCH0_*`, `NVIDIA_SET_HOST_INTR`, `NVIDIA_SCRATCH_TRIGGER`, `NVIDIA_SCRATCH_VALID`.
- Format bridge: `tegra_hdmi_set_format()` writes HDA format metadata into scratch registers and triggers HDMI-side reconfiguration.
- Playback overrides: `tegra_hdmi_pcm_prepare()` and `tegra_hdmi_pcm_cleanup()` wrap generic HDMI prepare/cleanup.
- `MODEL_TEGRA234` enables `codec->dp_mst`, `dyn_pin_out`, and `hdmi_intr_trig_ctrl`.

Dependencies/integration:
- Starts from `snd_hda_hdmi_generic_alloc()`, then parses codec/pins in `tegra_hdmi_init()`.
- Reuses Nvidia-style channel-map validation from local duplicated helpers.
- Integrates with generic HDMI PCM building, then overrides one playback stream’s ops in `tegra_hdmi_build_pcms()`.

Risks:
- `hda_find_pcm_by_type()` searches by `pcm_type` and assumes an HDMI PCM exists after generic build.
- Tegra234 changes scratch-register context from AFG to converter NID and changes interrupt mechanism; code branches on `codec->dp_mst` and `hdmi_intr_trig_ctrl`.
- Format signaling is out-of-band from normal HDA stream setup; mismatches could leave the HDMI side stale.

Study notes:
- The key novelty is not routing but cross-block signaling.
- Read `tegra_hdmi_set_format()` closely; it documents the scratch-register bit layout well.
