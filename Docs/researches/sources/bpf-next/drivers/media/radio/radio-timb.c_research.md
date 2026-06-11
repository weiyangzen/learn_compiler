# Research: sources/bpf-next/drivers/media/radio/radio-timb.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-timb.c`
- Purpose: Timberdale platform wrapper that exposes a radio `video_device` while delegating tuner and DSP functionality to two I2C V4L2 subdevices.
- Key symbols/config: `struct timbradio` holds platform data plus `sd_tuner`/`sd_dsp`; all tuner ioctls are simple `v4l2_subdev_call()` forwards; `v4l2_dev.ctrl_handler` is borrowed from the DSP subdevice.
- Dependencies/integration: requires `struct timb_radio_platform_data`, I2C adapter lookup, `v4l2_i2c_new_subdev_board()`, and a platform device.
- Risks/study notes: this file has almost no radio logic of its own, so behavior depends on the attached tuner/DSP subdrivers; probe fails if either subdevice is absent, with no fallback or partial registration.
