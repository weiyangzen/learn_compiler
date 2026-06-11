# Research: sources/bpf-next/drivers/block/ataflop.c

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/ataflop.c`
- Purpose: Atari floppy block driver for WD1772-based hardware. It manages media probing, request dispatch, DMA, whole-track buffering, formatting, disk-change detection, and block-device registration for up to `FD_MAX_UNITS` drives.
- Important symbols/config: `atari_disk_type[]` defines supported geometries and FDC speed/stretch behavior; `minor2disktype[]` maps minors to media formats; `unit[]` tracks per-drive runtime state; module params `UseTrackbuffer` and `UserSteprate[]`; boot param `floppy=` sets `DriveType`, track buffering, and step rates.
- Dependencies: Linux block layer (`blk-mq`, `gendisk`, request helpers), timers/completions/mutex/spinlock primitives, Atari-specific DMA/FDC/PSG interfaces (`atari_stdma`, `atari_stram`, `sound_ym`, `dma_wd`, FDC IRQs). Heavily tied to hardware register semantics via `FDC_READ/FDC_WRITE`.
- Integration role: `ataflop_queue_rq()` is the blk-mq entry point; request execution flows through `do_fd_action()` into calibrate/seek/read-write/format callbacks; `fd_locked_ioctl()` exposes floppy geometry/format ioctls; init allocates DMA buffers, disks, tag sets, probes hardware, and registers `FLOPPY_MAJOR`.
- Risks: extensive global mutable state (`fd_request`, `SelectedDrive`, `Req*`, `MotorOn`, `Probing`) makes concurrency reasoning difficult; hardware timeouts and timer/IRQ interplay are fragile; media-change detection is acknowledged as unreliable for write-protected disks; track-buffered multi-sector reads have fallback/error complexity; formatting and ioctl paths share runtime state with normal I/O.
- Study notes: trace `ataflop_queue_rq() -> setup_req_params() -> do_fd_action()` first; then study `fd_rwsec_done1()` for autodetect/error policy; finally inspect `finish_fdc()` and timers to understand cleanup, dummy seek, and motor/disk-change handling.
