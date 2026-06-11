# Research: sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-core.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-core.c`
**Purpose:** Main USB driver lifecycle for HD PVR: module params, firmware authorization handshake, device initialization, USB endpoint discovery, buffer allocation, optional I2C registration, and video-device registration. **Key symbols/config:** module params `video_nr`, `hdpvr_debug`, `default_video_input`, `default_audio_input`, `boost_audio`; `challenge()`, `device_authorization()`, `hdpvr_device_init()`, `hdpvr_probe()`, `hdpvr_disconnect()`. **Deps/integration:** depends on `hdpvr.h`, V4L2 device core, USB, optional I2C helpers, and buffer/video registration helpers from sibling files. **Risks:** the challenge-response auth flow is magic and firmware-version-sensitive; endpoint handling overrides the USB descriptor’s packet size with a hardcoded `8192`; probe cleanup is multi-stage and easy to regress. **Study notes:** firmware version drives defaults and `HDPVR_FLAG_AC3_CAP`; this file is the ownership root for `struct hdpvr_device`.
