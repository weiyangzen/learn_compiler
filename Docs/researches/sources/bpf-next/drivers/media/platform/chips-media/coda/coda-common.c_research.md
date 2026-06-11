# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-common.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-common.c`
Purpose: shared driver framework for CODA devices. It handles platform probe/remove, firmware loading, video-device registration, V4L2 ioctls, mem2mem scheduling, queue setup, controls, format negotiation, stream lifecycle, and context open/release.

Important symbols/configuration:
- Module params: `coda_debug`, `disable_tiling`, `disable_vdoa`, `enable_bwb`.
- Codec/device tables: `codadx6_codecs`, `codahx4_codecs`, `coda7_codecs`, `coda9_codecs`; `coda_*_video_device`; `coda_devdata[]`.
- V4L2 ioctl/m2m glue: `coda_ioctl_ops`, `coda_m2m_ops`, `coda_qops`.
- Context lifecycle: `coda_open()`, `coda_release()`, `set_default_params()`.
- Firmware/platform init: `coda_firmware_request()`, `coda_fw_callback()`, `coda_hw_init()`, `coda_probe()`, `coda_remove()`.

Dependencies:
- Kernel subsystems: platform/of, clk/reset, genalloc IRAM pool, PM runtime, debugfs, ida, workqueue.
- Media stack: V4L2 controls/events/ioctls, vb2, v4l2-mem2mem.
- Product-specific ops and IRQ handlers from `coda-bit.c` / `coda-jpeg.c`.
- Optional VDOA path through `imx-vdoa.h`.

Integration role:
- Central orchestrator: converts platform-specific device type data into registered mem2mem video nodes and per-open `coda_ctx`.
- Selects direct JPEG vs BIT ops, chooses supported formats, and wires generic streaming/job execution to codec-specific `coda_context_ops`.
- Manages firmware image upload/reordering and reinitialization across PM resume.

Risks:
- Format negotiation is stateful and queue-dependent; wrong ordering by userspace can leave capture format stale.
- EOS/STOP semantics are spread across buffer flags, meta lists, wakeups, and `V4L2_EVENT_EOS`; easy area for deadlocks or last-buffer bugs.
- `coda_approximate_timeperframe()` and compressed `framerate` encoding are nontrivial and may be sensitive to edge inputs.
- Probe/runtime resume assume firmware buffer and MMIO/register programming survive/require reinit depending on PM domain state.

Study notes:
- Start with `coda_open()` -> `set_default_params()` -> queue init -> controls.
- Then trace `VIDIOC_S_FMT`, `REQBUFS`, `STREAMON`, `device_run/job_ready`, and `STREAMOFF` to see how codec-specific ops are invoked.
- The `coda_video_device` tables are the key abstraction for exposing different nodes/capabilities per hardware generation.
