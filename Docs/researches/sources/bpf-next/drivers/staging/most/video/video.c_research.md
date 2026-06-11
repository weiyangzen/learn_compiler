# Research: sources/bpf-next/drivers/staging/most/video/video.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/most/video/video.c`
- Purpose: exposes a MOST RX channel as a V4L2 read/poll capture device carrying MPEG payloads.
- Key symbols: `struct most_video_dev`, `struct comp_fh`, `comp_vdev_open()/close()/read()/poll()`, V4L2 ioctl handlers, `comp_probe_channel()/disconnect_channel()/rx_completion()`. Format is hard-coded by `comp_set_format_struct()` to `V4L2_PIX_FMT_MPEG` with tiny placeholder geometry.
- Dependencies/integration: uses V4L2 core (`video_device`, `v4l2_device`, `v4l2_fh`) and MOST core MBO delivery. `comp_probe_channel()` only accepts RX channels of type `MOST_CH_SYNC` or `MOST_CH_ISOC`.
- Risks: single-open policy is implemented via `atomic_t access_ref` initialized to `-1` and checked with `atomic_inc_and_test()`, which is unusual and worth re-validating; `mute` is a workaround for a core-level lifetime bug acknowledged in comments; teardown simulates missing core disconnect callbacks in module exit.
- Study notes: data path is queue-based (`pending_mbos` protected by `list_lock`), read consumes MBOs incrementally via per-file `fh->offs`, and no streaming/buffer queue API is implemented, only read/poll.
