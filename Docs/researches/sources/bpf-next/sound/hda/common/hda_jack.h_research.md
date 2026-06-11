# Research: sources/bpf-next/sound/hda/common/hda_jack.h

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/hda_jack.h`
Public jack-detection interface and data structures for HDA codecs.

Important symbols:
- `struct hda_jack_tbl` is the persistent jack record: pin/device IDs, unsolicited tag, callbacks, cached `pin_sense`, gating relationships, type, button state, and `snd_jack *`.
- `struct hda_jack_callback` carries per-callback function pointer, unsolicited result, and arbitrary `private_data`.
- Detection/report helpers include `snd_hda_jack_detect_enable[_callback]_mst()`, `snd_hda_jack_pin_sense()`, `snd_hda_jack_detect_state_mst()`, `snd_hda_jack_add_kctl_mst()`, `snd_hda_jack_report_sync()`, `snd_hda_jack_unsol_event()`, and `snd_hda_jack_poll_all()`.
- Inline wrappers provide non-MST forms for the common `dev_id == 0` case.

Dependencies and integration:
- Depends on ALSA jack infrastructure and `struct auto_pin_cfg`.
- Implemented by `jack.c`; used from codec PM/resume and jack-building flows.

Risks and study notes:
- DP MST support is explicit in the API shape; many helpers take `dev_id`.
- `block_report`, `gating_jack`, and button routing indicate jack reporting is more stateful than simple presence detection.
