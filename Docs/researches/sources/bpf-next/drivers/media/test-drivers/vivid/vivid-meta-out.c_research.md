# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-out.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-out.c`
Implements webcam-only metadata output with `V4L2_META_FMT_VIVID`. Queue management mirrors metadata capture but uses the shared output thread; `vivid_meta_out_process()` interprets the incoming struct as brightness/contrast/saturation/hue and pushes those values into live V4L2 controls, effectively using metadata output as a control side channel that changes image state. Dependencies are VB2, output thread helpers, and capture-side user controls. Main risk is asynchronous control mutation from buffer contents with no semantic validation beyond fixed struct size.
