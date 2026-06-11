# Research: sources/bpf-next/sound/hda/core/hdmi_chmap.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/hdmi_chmap.c`
- Purpose: HDMI/CEA channel-allocation and ALSA channel-map glue for HD-audio HDMI pins; selects CEA `CA` values, programs HDMI slot/channel mapping, and exposes user-facing ALSA chmap controls.
- Important symbols: `enum cea_speaker_placement`, `eld_speaker_allocation_bits[]`, `hdmi_channel_mapping[][]`, ordered `channel_allocations[]`, conversion helpers `snd_hdac_chmap_to_spk_mask()`, `snd_hdac_spk_to_chmap()`, allocation selectors `hdmi_channel_allocation_spk_alloc_blk()` and `hdmi_manual_channel_allocation()`.
- Dependencies/config: Uses HDA verbs such as `AC_VERB_SET_HDMI_CHAN_SLOT`/`GET_HDMI_CHAN_SLOT`, ALSA chmap control APIs, and `struct hdac_chmap` ops hooks. `init_channel_allocations()` must run before allocation lookup; `snd_hdac_register_chmap_ops()` wires that up.
- Integration role: Called by HDMI codec/pin logic to derive `CA`, set converter channel count, program pin slot mapping, and advertise/remap channel maps via `snd_hdac_add_chmap_ctls()`.
- Risks: Table-driven logic is order-sensitive; comments explicitly note multiple candidates can map to the wrong `CA`. `hdmi_channel_mapping[ca][1] == 0` lazily mutates a global mapping table, so correctness depends on valid `ca` and single canonical generation path. Manual chmap path silently skips unassigned channels.
- Study notes: Follow the two-step translation `ELD spk_alloc -> spk_mask -> CA`, then the reverse mapping via `to_cea_slot()`/`from_cea_slot()`. The control `put` path only allows changes in early PCM states and validates with optional driver hooks.
