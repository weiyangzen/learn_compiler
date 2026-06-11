# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.h`
- Purpose: output-side declarations for vivid video output support.
- Important symbols: exports `vivid_vid_out_qops`, `vivid_update_format_out()`, output format/selection/overlay/fbuf/audio/output/timings entry points.
- Dependencies: vivid device state plus V4L2/vb2 types.
- Integration role: header contract for TX-facing vivid modules.
- Risks: like the capture header, it exposes many IOCTL entry points but no policy; synchronization assumptions live in the `.c`.
- Study notes: use alongside `vivid-vid-cap.h` to see capture/output symmetry.
