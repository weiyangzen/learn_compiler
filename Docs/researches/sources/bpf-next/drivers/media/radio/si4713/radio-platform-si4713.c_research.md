# Research: sources/bpf-next/drivers/media/radio/si4713/radio-platform-si4713.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/radio/si4713/radio-platform-si4713.c`
- Purpose: platform-device V4L2 radio wrapper around an existing Si4713 I2C subdevice.
- Important symbols: `struct radio_si4713_device`, `radio_si4713_fops`, `radio_si4713_ioctl_ops`, `radio_si4713_pdriver_probe/remove`.
- Dependencies: V4L2 device/video/subdev APIs, `platform_data` carrying an `i2c_client *`, and `si4713.h` definitions.
- Integration role: registers a `video_device` with TX capabilities and forwards tuner/modulator ioctls to the subdevice through `v4l2_device_call_until_err`.
- Risks: `pdev->dev.platform_data` is mandatory and legacy; remove path expects `platform_get_drvdata(pdev)` to yield a `v4l2_device *`, but probe never stores one explicitly in this file, so that coupling depends on external V4L2/platform behavior.
- Study notes: locking is centralized at `radio_dev.lock`, but the comment says actual serialization is done in the subdevice too, so the wrapper is intentionally thin.
