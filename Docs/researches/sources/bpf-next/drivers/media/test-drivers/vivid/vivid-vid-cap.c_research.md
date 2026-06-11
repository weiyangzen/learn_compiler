# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.c

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.c`
- Purpose: capture-side implementation for the `vivid` V4L2 test driver. It wires vb2 queue ops, format negotiation, crop/compose selection, input/tuner/EDID handling, and synthetic signal behavior for webcam/TV/S-Video/HDMI capture modes.
- Important symbols: `webcam_sizes` / `webcam_intervals` constrain webcam modes; `vivid_vid_cap_qops` exposes the vb2 capture lifecycle; `vivid_update_quality()` and `vivid_get_quality()` synthesize color/gray/noise from routing and TV frequency; `vivid_update_format_cap()` is the central state reset path; `vivid_[g|try|s]_fmt_vid_cap()` implement mp/single-planar format IOCTLs; selection handlers mutate `crop_cap`, `compose_cap`, and `fmt_cap_rect`.
- Dependencies: heavy use of V4L2 core helpers, vb2, test-pattern-generator (`tpg_*`), vivid device state from `struct vivid_dev`, and cross-file helpers such as `vivid_get_format()`, `fmt_sp2mp_func()`, connection helpers, and kthread start/stop routines.
- Integration role: this is the RX side control plane for vivid. It translates current input type and signal mode into buffer layout, colorspace metadata, field mode, timings, and emitted status/events; it also keeps capture controls and source routing synchronized with output instances and EDID/CEC state.
- Risks: lots of state coupling across `input`, `field_cap`, `std_cap`, `dv_timings_cap`, crop/compose rectangles, and control handlers; many `-EBUSY` guards depend on vb2 queue state; capture behavior changes subtly between webcam/scaler/crop/compose paths; HDMI EDID and connected-output updates are easy places for stale cross-instance state.
- Study notes: follow `vivid_update_format_cap()` first, then `try/s_fmt`, then the selection setters. For streaming behavior, pair `vid_cap_*` queue ops with the generator thread code. For tuner emulation, inspect `tv_freq`, `std_signal_mode`, and `dv_timings_signal_mode` branches.
