# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-cs53l32a.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-cs53l32a.c`
**Purpose:** Board-routing adapter for CS53L32A audio hardware on OnAir-style devices. **Key symbols/config:** `routing_scheme1`, `routing_schemes[]`, `pvr2_cs53l32a_subdev_update()`. **Deps/integration:** consumes pvrusb2 input state and issues `audio->s_routing` on the subdevice. **Risks:** routing values are magic and sparse; invalid scheme/input only logs. **Study notes:** complements `pvrusb2-audio.c` but for a different audio chip and routing scheme enum.
