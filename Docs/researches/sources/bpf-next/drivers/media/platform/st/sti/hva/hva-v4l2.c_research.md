# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-v4l2.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-v4l2.c`
- Purpose: V4L2 mem2mem front-end and platform glue for the ST HVA encoder. It exposes `/dev/video*`, manages per-file encode contexts, validates V4L2 formats/controls, queues vb2 buffers, and hands work to codec-specific `struct hva_enc` backends.
- Important symbols: `hva_encoders[]` hard-wires two encoder backends (`nv12h264enc`, `nv21h264enc`). `set_default_params()` seeds default NV12/H.264 state. `hva_try_fmt_*` and `hva_s_fmt_*` enforce resolution and alignment rules. `hva_ctrls_setup()` installs H.264-oriented controls. `hva_run_work()` is the actual encode worker dispatched from `hva_device_run()`.
- Dependencies: heavy use of V4L2 m2m/vb2 APIs, DMA-contig memory, V4L2 control framework, and hardware/codec hooks from `hva.h` and `hva-hw.h`. Power management delegates to `hva_hw_runtime_suspend/resume`; probe/remove delegate to `hva_hw_probe/remove`.
- Integration role: sits between userspace V4L2 ioctls and encoder implementations. It registers supported formats from encoder descriptors, opens the selected encoder when both queues start, and keeps a device-level instance registry/workqueue.
- Risks: queue start/stop ordering is subtle; encoder open/close depends on both output and capture queues reaching the right state. `hva_qbuf()` trusts capture `bytesused` as header payload metadata. Buffer preparation caches physical/virtual addresses once, so later format changes rely on vb2 busy checks being correct. Error paths increment counters and requeue buffers, but partial state cleanup is nontrivial.
- Study notes: the useful execution path is `open -> set_default_params -> S_FMT/controls -> start_streaming -> hva_open_encoder -> queue_work -> hva_run_work`. Also note the separate width/height alignment model: userspace-visible frame size can differ from `aligned_width/aligned_height`.
