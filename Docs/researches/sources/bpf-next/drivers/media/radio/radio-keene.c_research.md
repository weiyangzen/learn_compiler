# Research: sources/bpf-next/drivers/media/radio/radio-keene.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-keene.c`
- Purpose: USB FM transmitter driver for the Keene device, presenting a V4L2 radio/modulator node and controlling transmit frequency, power, compression gain, stereo, mute, and preemphasis.
- Important symbols/deps: `struct keene_device`, HID-style control transfers `keene_cmd_main()` and `keene_cmd_set()`, modulator ioctls rather than tuner ioctls, controls `V4L2_CID_TUNE_POWER_LEVEL`, `V4L2_CID_TUNE_PREEMPHASIS`, `V4L2_CID_AUDIO_COMPRESSION_GAIN`, suspend/resume that replays configuration.
- Integration/risk/study notes: probe includes a product-string sanity check because the USB ID collides with another device. Risks: protocol is still magic-value driven, TX power conversion is a linear formula without visible validation beyond control bounds, and disconnect stores a `v4l2_device *` in interface data instead of the outer struct.
