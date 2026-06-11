# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-vbi.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-vbi.c`
- Purpose: vb2 queue operations for raw VBI capture.
- Important symbols: `vbi_queue_setup()`, `vbi_buffer_prepare()`, `vbi_buffer_queue()`, and exported `au0828_vbi_qops`.
- Dependencies/integration: plugs into the analog streaming path in `au0828-video.c`; start/stop streaming delegates to shared analog helpers.
- Risks/study notes: VBI buffer sizing is simple `width * height * 2`, matching how the isoc copy path peels interleaved data before video payload.
