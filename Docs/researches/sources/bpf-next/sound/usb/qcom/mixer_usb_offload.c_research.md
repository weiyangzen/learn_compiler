# Research: sources/bpf-next/sound/usb/qcom/mixer_usb_offload.c

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/qcom/mixer_usb_offload.c`
- Purpose: adds read-only ALSA controls that expose USB offload routing chosen by the SoC USB backend.
- Key pieces: card/PCM index packing macros (`PCM_IDX`, `CARD_IDX`), getter/info pairs for “mapped card” and “mapped PCM”, and `snd_usb_offload_create_ctl()` which creates per-playback-PCM controls.
- Dependencies/integration: bridges USB-audio card state to `snd_soc_usb_update_offload_route()` from the ASoC USB backend. Controls are attached during Qualcomm offload probe.
- Risks/study notes: global `snd_kcontrol_new` templates are mutated in place before each `snd_ctl_new1()` call; that is fine in the current sequential creation path but is not reentrant-friendly. Getters suppress backend errors by returning 0 after stuffing `-1` sentinel values.
