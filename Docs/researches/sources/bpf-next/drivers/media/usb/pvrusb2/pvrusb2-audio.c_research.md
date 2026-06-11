# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-audio.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-audio.c`
**Purpose:** Board-routing adapter for MSP3400 audio subdevices. **Key symbols/config:** `routing_scheme0`, `routing_def0`, `routing_schemes[]`, `pvr2_msp3400_subdev_update()`. **Deps/integration:** consumes `hdw->hdw_desc->signal_routing_scheme` and `hdw->input_val` from pvrusb2 hardware state, then calls the MSP3400 subdevice `s_routing`. **Risks:** direct `sd->ops->audio->s_routing` call assumes the op exists; invalid scheme/input only logs and returns. **Study notes:** pvrusb2 uses tiny per-chip adapter files like this to translate abstract input selections into chip-specific routing constants.
