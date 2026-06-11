# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-dec.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-dec.c`
- Purpose: MJPEG decoder backend implementing `struct delta_dec` via firmware IPC.
- Important symbols: private `struct delta_mjpeg_ctx`, `delta_mjpeg_ipc_open()`, `delta_mjpeg_ipc_decode()`, `delta_mjpeg_decode()`, error classification helpers, exported decoder descriptor `mjpegdec`.
- Dependencies: DELTA core API, IPC layer, header parser (`delta-mjpeg.h`), and firmware ABI structs (`delta-mjpeg-fw.h`).
- Integration role: this is the only concrete decoder registered in `delta-v4l2.c`. It parses JPEG headers locally, negotiates stream/frame info, allocates output frames from the generic core, and submits decode commands to firmware.
- Risks: first access unit is consumed primarily for header discovery; resolution limit is only area-based (`DELTA_MAX_RESO`), not independent width/height caps; output assumes NV12 is available only through the firmware’s “decimated” path with `JPEG_ADDITIONAL_FLAG_420MB`.
- Study notes: `decode()` has two phases: before `ctx->header` exists, it only parses headers; after that, it opens firmware lazily and starts real decode. That split explains why stream startup in `delta-v4l2.c` decodes a header AU first.
