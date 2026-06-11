# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2.h`
- Purpose: shared pvrusb2 driver constant definition.
- Important symbols: `#define PVR_NUM 20`.
- Integration role: bounds per-unit module parameter arrays such as `video_nr[]` and `radio_nr[]`.
- Risks/study notes: comment notes extra devices still work but lose indexed parameter support if the cap is too small.
