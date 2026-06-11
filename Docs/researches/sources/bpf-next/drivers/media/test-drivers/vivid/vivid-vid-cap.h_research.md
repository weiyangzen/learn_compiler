# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.h`
- Purpose: public capture-side declarations for vivid video capture support.
- Important symbols: exports `vivid_update_quality()`, `vivid_update_format_cap()`, output-connection update helpers, standard string tables, `vivid_vid_cap_qops`, and the capture IOCTL entry points.
- Dependencies: requires `struct vivid_dev`, vb2, and V4L2 types from included kernel headers elsewhere.
- Integration role: shared contract between capture implementation and other vivid compilation units.
- Risks: the extern arrays `vivid_standard[]` and `vivid_ctrl_standard_strings[]` must stay synchronized, matching the comment in the `.c`.
- Study notes: use this header as the index of capture-facing operations; actual policy lives in `vivid-vid-cap.c`.
