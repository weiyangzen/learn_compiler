# Research: sources/bpf-next/drivers/media/usb/go7007/go7007-usb.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/go7007-usb.c`
- Purpose: USB transport/backend for GO7007 capture boards, covering device identification, board-specific capability tables, HPI command transport, EZ-USB I2C transport, URB setup, and probe/disconnect.
- Important symbols: `struct go7007_usb_board` embeds `go7007_board_info`; static `board_*` tables encode sensor/audio/tuner wiring per product. `go7007_usb_id_table` maps USB IDs and device revisions to board IDs.
- HPI transport: two write paths exist, `go7007_usb_ezusb_write_interrupt()` for EZ-USB mediated register access and `go7007_usb_onboard_write_interrupt()` for onboard HPI framing. `go7007_usb_interface_reset()` also resets EZ-USB buffers when needed.
- Streaming path: interrupt URB populates `go->interrupt_value/data`; bulk URBs on video/audio endpoints feed `go7007_parse_video_stream()` and `go->audio_deliver`. `go7007_usb_stream_start/stop()` submit/kill 8 URBs per stream.
- I2C integration: boards with `GO7007_USB_EZUSB_I2C` get a second `i2c_adapter` implemented through vendor requests `0x24/0x25`. This is distinct from the onboard-I2C driver in `go7007-i2c.c`.
- Probe logic: allocates `go7007`, chooses HPI ops, boots the encoder, optionally registers EZ-USB I2C, reclassifies ambiguous XMen IDs into Pelco Endura or Adlink MPG24 by probing I2C/GPIO, detects tuner variants on PX-TV402U, allocates URBs, then calls `go7007_register_encoder()`.
- Risks/study notes: a large amount of board support is encoded as static magic tables and hardcoded endpoint numbers. Error unwinding in `allocfail` always returns `-ENOMEM` even for non-memory failures, which can hide root cause. USB 1.1 use on EZ-USB boards is explicitly warned to corrupt streams.
