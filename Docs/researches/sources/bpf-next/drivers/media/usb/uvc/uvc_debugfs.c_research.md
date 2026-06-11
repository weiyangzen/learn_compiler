# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_debugfs.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_debugfs.c`
- Purpose: debugfs exposure for per-stream UVC statistics.
- Important symbols/configuration: `uvc_debugfs_root_dir`, `UVC_DEBUGFS_BUF_SIZE`, `uvc_debugfs_stats_fops`; stream directories are named `bus-dev-intf`.
- Dependencies: debugfs, USB identifiers, and `uvc_video_stats_dump()`.
- Integration role: `uvc_debugfs_init()` creates a global `uvcvideo` directory under `usb_debug_root`; `uvc_debugfs_init_stream()` adds a read-only `stats` file for each registered stream.
- Risks: output is snapshot-at-open only; fixed-size `1024`-byte buffer may truncate statistics depending on `uvc_video_stats_dump()`.
- Study notes: low-risk observability hook, separate from the data path.
