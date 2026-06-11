# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.c`
- Purpose: stream device setup/registration and encoder/decoder/passthrough start-stop control.
- Important symbols: V4L2 fops tables; `ivtv_stream_info[]`; `ivtv_streams_setup`, `ivtv_streams_register`, `ivtv_streams_cleanup`; capture helpers `ivtv_start_v4l2_encode_stream`, `ivtv_stop_v4l2_encode_stream`; decode helpers `ivtv_start_v4l2_decode_stream`, `ivtv_stop_v4l2_decode_stream`; `ivtv_passthrough_mode`.
- Dependencies: queue allocation, mailbox commands, IRQ mask manipulation, VBI setup, firmware health checks, fileops, YUV support, and cx2341x control handler state.
- Integration role: owns stream object initialization and the transition from idle device state into active firmware capture/playback modes.
- Risks: startup/shutdown sequences are firmware-sensitive and interleave subdev streaming, IRQ masks, timers, atomic counters, and special passthrough cases. Misordered cleanup could strand busy flags or interrupts.
- Study notes: `ivtv_stream_info[]` is the compact map from internal stream type to V4L2 node, DMA direction, and capabilities; VBI setup logic here feeds directly into `ivtv-vbi.c`.
