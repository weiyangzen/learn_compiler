# Research: sources/bpf-next/sound/hda/codecs/hdmi/nvhdmi.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/nvhdmi.c`
Purpose: Nvidia HDMI/DP driver wrapper that selects between legacy and generic probe styles, adds Nvidia-specific channel-map validation, DP MST/audio-component plumbing, and dynamic pin-out behavior.

Important symbols/configuration:
- Two probe modes: `MODEL_GENERIC` and `MODEL_LEGACY`.
- Nvidia channel-map hooks: `nvhdmi_chmap_cea_alloc_validate_get_type()` and `nvhdmi_chmap_validate()`.
- Port mapping is trivial and NID-based: `nvhdmi_pin2port()`, `nvhdmi_port2pin()`.
- Audio-component ops use generic HDMI exported helpers for notifier bind/unbind and ELD notify.
- `probe_generic()` enables `codec->dp_mst`, `dyn_pin_out`, `nv_dp_workaround`, custom chmap ops, and `link_down_at_suspend`.

Dependencies/integration:
- Generic mode calls `snd_hda_hdmi_generic_alloc/parse/init_per_pins` plus `snd_hda_hdmi_acomp_init()`.
- Legacy mode reuses `snd_hda_hdmi_generic_probe()` but still layers in Nvidia policy flags.
- Depends on HDMI core exports and DRM audio-component interfaces.

Risks:
- Port mapping assumes widget numbering starts at NID 4 with unit stride; that is simple but brittle if reused beyond listed IDs.
- The 2-channel fixed speaker-allocation rule changes chmap validation semantics relative to generic HDMI.
- `dyn_pin_out` plus `link_down_at_suspend` makes suspend/resume behavior vendor-specific.

Study notes:
- This file is mostly policy glue, not low-level verb logic.
- Compare `probe_generic()` with `probe_legacy()` to see how much capability comes from the common HDMI core now.
