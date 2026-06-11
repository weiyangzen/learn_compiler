# Research: sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-control.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-control.c`
**Purpose:** USB control-path helpers for configuring bitrate, audio, video standard/input, picture controls, and querying detected signal metadata. **Key symbols/config:** `hdpvr_config_call()`, `get_video_info()`, `get_input_lines_info()`, `hdpvr_set_bitrate()`, `hdpvr_set_audio()`, `hdpvr_set_options()`; control values come from `CTRL_*` constants in `hdpvr.h`. **Deps/integration:** serializes vendor requests with `dev->usbc_mutex`; called from probe/init and V4L2 control/ioctl paths in other files. **Risks:** `hdpvr_set_options()` ignores return codes from individual writes, so partial device programming is possible; some helpers normalize success to `0`, others return raw USB lengths. **Study notes:** this file is the clearest view of the HD PVR control protocol.
