# Research: sources/bpf-next/drivers/media/radio/radio-raremono.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-raremono.c`
- Purpose: USB HID driver for Thanko’s Raremono AM/FM/SW receiver, exposing three frequency bands through V4L2.
- Key symbols/config: `bands[]` defines FM/AM/SW ranges, `raremono_cmd_main()` sends the main HID frequency command, `vidioc_enum_freq_bands()` advertises per-band capabilities, and probe performs an extra device-ID read to distinguish this device from Si470x hardware sharing the same USB IDs.
- Dependencies/integration: uses `usb_control_msg()` HID-class requests, V4L2 radio ioctls, and a minimal `v4l2_device`/`video_device` wrapper.
- Risks/study notes: band selection in `vidioc_s_frequency()` is heuristic from frequency thresholds, not explicit user band choice; no mute/seek/RDS support; initial `raremono_cmd_main()` call in probe ignores its return value.
