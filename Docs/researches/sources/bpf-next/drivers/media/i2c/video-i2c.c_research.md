# Research: sources/bpf-next/drivers/media/i2c/video-i2c.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/i2c/video-i2c.c`
Generic V4L2 capture driver for simple I2C thermal/video sensors, currently Panasonic AMG88xx and Melexis MLX90640, using regmap-backed reads and a kernel thread to periodically fill vb2 buffers. Key structures are `video_i2c_chip` (per-chip ops/config), `video_i2c_data`, vb2 queue ops, frame-interval tables, optional hwmon and nvmem support, and chip-specific `setup`/`xfer`/`set_power` functions. It integrates as a full `video_device` rather than a subdev, bridging slow sensor register reads into userspace capture and runtime PM; risks are polling-thread timing drift, no hardware-triggered frame sync, limited format/size flexibility, and MLX90640 EEPROM/NVMEM exposure via direct regmap reads. Study notes: understand the per-chip descriptor pattern, then follow `start_streaming` spawning `video_i2c_thread_vid_cap`.
