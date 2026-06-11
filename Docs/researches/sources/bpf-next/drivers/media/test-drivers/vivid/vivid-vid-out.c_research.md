# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.c

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.c`
- Purpose: output-side counterpart to `vivid-vid-cap.c`, implementing vb2 output queue ops, output format negotiation, crop/compose/overlay/fbuf handling, output selection, audio output selection, standards/timings, and source-change propagation to connected inputs.
- Important symbols: `vivid_vid_out_qops`; `vivid_update_format_out()` as the main output reset path; `vivid_[g|try|s]_fmt_vid_out()` for multi-planar negotiation; overlay/fbuf handlers (`vidioc_*_overlay`, `vivid_vid_out_g_fbuf`, `vivid_vid_out_s_fbuf`); `vidioc_subscribe_event()` handles source-change subscriptions for RX devices.
- Dependencies: vivid common helpers, vivid OSD/framebuffer state, vb2, timing helpers, and generator thread start/stop functions.
- Integration role: TX-side control/data-plane configuration. It updates sink geometry/colorspace, enforces output-side crop/compose/scaling rules, and notifies connected capture instances when output changes can affect loopback/source state.
- Risks: busy-queue exceptions are asymmetric: colorspace may be changed while streaming, but geometry/pixelformat/field may not; crop/compose scaling math uses `factor` for fielded formats and is easy to misread; output overlay enablement depends on `fmt_out->can_do_overlay`.
- Study notes: compare with capture path to see mirrored logic and intentional differences, especially around busy-stream behavior and overlay/fbuf support.
