# Research: sources/bpf-next/drivers/media/v4l2-core/Kconfig

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/Kconfig`
Purpose: defines build-time feature switches for the generic V4L2 core and helper modules. Important symbols visible here are `VIDEO_V4L2_SUBDEV_API`, `VIDEO_ADV_DEBUG`, `VIDEO_FIXED_MINOR_RANGES`, `VIDEO_TUNER`, `V4L2_JPEG_HELPER`, `V4L2_H264`, `V4L2_VP9`, `V4L2_MEM2MEM_DEV`, `V4L2_FLASH_LED_CLASS`, `V4L2_FWNODE`, `V4L2_ASYNC`, `V4L2_CCI`, `V4L2_CCI_I2C`, and `V4L2_ISP`. Dependencies/selects show subsystem coupling: e.g. subdev API depends on `VIDEO_DEV && MEDIA_CONTROLLER`, flash support selects async and subdev APIs, and CCI-I2C selects `REGMAP_I2C`. Integration role: these symbols decide which core objects in `drivers/media/v4l2-core` are built and which helper APIs downstream drivers may rely on. Study note: for this subset, `V4L2_ASYNC`, `V4L2_CCI`, `V4L2_CCI_I2C`, `VIDEO_TUNER`, and `VIDEO_V4L2_SUBDEV_API` are the relevant switches.
