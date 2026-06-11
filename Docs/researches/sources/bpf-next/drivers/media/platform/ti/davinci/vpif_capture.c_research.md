# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.c`
- Purpose: V4L2 capture frontend for DaVinci VPIF input channels. It manages vb2 capture queues, format/standard/DV-timings ioctls, IRQ-driven buffer rotation, subdevice selection, and probe-time notifier/subdevice setup.
- Important symbols: vb2 ops (`vpif_buffer_prepare`, `vpif_start_streaming`, `vpif_stop_streaming`), ISR `vpif_channel_isr`, format logic (`vpif_update_std_info`, `vpif_try_fmt_vid_cap`, `vpif_g_fmt_vid_cap`), input routing (`vpif_set_input`), and async/legacy probe paths (`vpif_async_bound`, `vpif_capture_get_pdata`, `vpif_probe`).
- Dependencies: shared VPIF helpers, `vpif_capture.h` data structures, V4L2 subdev and fwnode APIs, optional I2C-instantiated subdevices, and platform data callbacks such as `setup_input_channel_mode` and `setup_input_path`.
- Integration role: this is the userspace `/dev/video*` capture endpoint layered on top of `vpif.c` low-level programming and external decoder/sensor subdevices.
- Risks: interrupt-driven field handling is fragile in interlaced mode and depends on `field_id` resynchronization; queue logic assumes valid `cur_frm`/`next_frm` once streaming starts; `g_fmt` uses a `pad get_fmt` call with `NULL` state and hard-coded code mappings for only a few media-bus formats; raw Bayer handling is special-cased and bypasses preset-table lookup.
- Study notes: follow `vpif_s_std()`/`vpif_s_dv_timings()` into `vpif_update_std_info()`, then `vpif_start_streaming()` into `vpif_set_video_params()` to understand how userspace choices become register programming.
