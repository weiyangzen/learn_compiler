# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.c`
Purpose: V4L2/cx2341x control callbacks for encode/decode settings and volatile decoder timing state.

Important symbols/configuration:
- `ivtv_s_stream_vbi_fmt`: lazily allocates `vbi.sliced_mpeg_data[]`, toggles MPEG VBI insertion, and auto-populates a default sliced service set when needed.
- `ivtv_s_video_encoding`: adjusts active decoder subdevice format width for MPEG-1 half-width handling.
- `ivtv_s_audio_sampling_freq`: maps menu index to `44100/48000/32000` and pushes clock changes to audio subdevices.
- `ivtv_s_audio_mode`: stores dualwatch stereo mode state.
- `ivtv_g_pts_frame`: caches decoder timing from firmware mailbox command `CX2341X_DEC_GET_TIMING_INFO`.
- `ivtv_s_ctrl` handles decoder audio playback mode cluster by issuing `CX2341X_DEC_SET_AUDIO_MODE`.
- Exported ops tables: `ivtv_cxhdl_ops`, `ivtv_hdl_out_ops`.

Dependencies/integration:
- Relies on `struct ivtv` layout from `ivtv-driver.h`, mailbox helpers, VBI helpers, and the cx2341x/V4L2 control framework.
- Registered during probe in `ivtv-driver.c` via `itv->cxhdl.ops = &ivtv_cxhdl_ops`; decoder-only output controls are added for cards with video output.

Risks:
- Hardcoded `kmalloc(2049)` is called out in comment; size coupling to MPEG VBI insertion format is non-obvious.
- `ivtv_g_pts_frame` returns cached values if valid; cache invalidation correctness depends on code outside this file.
- Audio sampling frequency uses an index, not Hz directly, so caller/menu ordering must remain stable.

Study notes:
- This file is the main bridge between generic cx2341x controls and ivtv-specific hardware/mailbox behavior.
- The volatile PTS/frame controls are decoder-output specific, not general capture controls.
