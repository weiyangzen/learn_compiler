# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.c`
- Purpose: chip-level routing adapter for the WM8775 audio ADC subdevice.
- Important symbols: `pvr2_wm8775_subdev_update()` maps `PVR2_CVAL_INPUT_RADIO` to route `1`, all other inputs to route `2`, then calls `sd->ops->audio->s_routing`.
- Dependencies: `pvrusb2-hdw-internal.h`, V4L2 subdev audio ops.
- Integration role: keeps external audio input routing synchronized with pvrusb2’s current logical input.
- Risks: same unchecked function-pointer assumption as the SAA7115 path.
- Study notes: audio routing policy is intentionally simple: radio gets a dedicated source, everything else shares one input.
