# Research: sources/bpf-next/drivers/media/usb/hackrf/hackrf.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hackrf/hackrf.c`
**Purpose:** Full USB/V4L2 SDR driver for HackRF One, exposing separate RX and TX `video_device`s with vb2 queues and vendor-control programming. **Key symbols/config:** `hackrf_dev`, `hackrf_ctrl_msg()`, `hackrf_set_params()`, `hackrf_urb_complete_in/out()`, `hackrf_vb2_ops`, module param `enable_rf_gain_ctrl`; command IDs like `CMD_SET_FREQ`, `CMD_SAMPLE_RATE_SET`, `CMD_AMP_ENABLE` encode the device USB protocol. **Deps/integration:** built on USB core, V4L2 SDR ioctls, vb2-vmalloc, V4L2 controls; integrates frequency/gain/bandwidth controls with USB programming and bulk URBs for streaming. **Risks:** RX/TX are mutually exclusive and coordinated through shared flag bits; many state changes depend on flag bookkeeping being correct, URBs are always resubmitted from completion handlers, and control updates call into hardware frequently; RF gain control is intentionally grabbed by default because the amplifier can be damaged. **Study notes:** follow probe → queue init → control registration → `start_streaming()` → URB callbacks; the driver mirrors some RX/TX settings by setting opposite-side dirty bits.
