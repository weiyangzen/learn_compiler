# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-empress.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-empress.c`
- Purpose: exposes an MPEG capture node for boards with an onboard encoder (“empress”), reusing the transport-stream DMA path.
- Important symbols/config: `empress_nr[]`, `start_streaming()`/`stop_streaming()`, MPEG-only format ops (`VIDIOC_*FMT*` returning `V4L2_PIX_FMT_MPEG`), `empress_ctrl_filter()`, and `empress_init()`/`empress_fini()`.
- Dependencies: vb2 TS helpers from `saa7134-ts.c`, V4L2 control/event APIs, pad-format calls to the encoder subdevice (`saa_call_all(dev, pad, get/set_fmt, ...)`), and the common tuner/input ioctls from the analog side.
- Integration role: registers as `SAA7134_MPEG_EMPRESS`; `empress_init()` allocates a dedicated `video_device`, builds a vb2 queue whose `drv_priv` points at `dev->ts_q`, merges selected controls from the analog device and encoder subdev, and registers a capture node.
- Risks: `VB2_USERPTR` is intentionally unsupported because the DMA engine needs page-aligned starts; `stop_streaming()` toggles `SPECIAL_MODE` as a reset sequence and may affect broader chip state; signal-change work currently only logs.
- Study notes: the data plane is TS, not raw video; format negotiation is mostly a proxy to the encoder subdevice, with size forced to `TS_PACKET_SIZE * dev->ts.nr_packets`.
