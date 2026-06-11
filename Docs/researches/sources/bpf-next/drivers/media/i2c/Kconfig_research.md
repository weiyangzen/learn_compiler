# Research: sources/bpf-next/drivers/media/i2c/Kconfig

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/i2c/Kconfig`
- Purpose: major Kconfig menu for media I2C subdevices, covering camera sensors, lenses, flash, miscellaneous V4L2 subdevices, and legacy ancillary audio/video chips.
- Important symbols/configuration: `VIDEO_IR_I2C`; large `VIDEO_CAMERA_SENSOR` and `VIDEO_CAMERA_LENS` menus; many individual sensor/bridge/decoder/encoder configs with `depends on` and `select` relationships; downstream `source` inclusions for subdirectories.
- Dependencies: broad linkage to `VIDEO_DEV`, `I2C`, `MEDIA_CAMERA_SUPPORT`, GPIO/OF/ACPI/PM, and V4L2 helper libraries like `V4L2_CCI_I2C`, `MEDIA_CONTROLLER`, `V4L2_FWNODE`.
- Integration role: this is the build-time feature map for the whole media I2C subsystem.
- Risks: heavy use of `select` can pull in sizeable dependency sets implicitly; visibility of some legacy menus depends on `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Study notes: for the specific source files in this prompt, relevant symbols are `VIDEO_AD5820`, `VIDEO_ADP1653`, `VIDEO_ADV7170`, and `VIDEO_ADV7175`.
