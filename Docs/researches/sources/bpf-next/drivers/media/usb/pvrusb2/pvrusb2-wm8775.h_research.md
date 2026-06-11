# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.h`
- Purpose: internal declaration for the WM8775 update hook.
- Important symbols: `pvr2_wm8775_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *)`.
- Dependencies: `pvrusb2-hdw-internal.h`.
- Integration role: lets the hardware layer call into the WM8775-specific adapter.
- Risks/study notes: no public ABI surface beyond the single helper.
