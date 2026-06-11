# Research: sources/bpf-next/drivers/media/i2c/alvium-csi2.c

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/alvium-csi2.c`
- Purpose: V4L2 subdevice driver for Allied Vision Alvium CSI-2 cameras over I2C/CCI; it discovers BCRM/GenCP capabilities, configures CSI-2 transport, exposes controls, and starts/stops streaming with runtime PM.
- Important symbols: `alvium_csi2_fmts` maps media-bus formats to Alvium MIPI/Bayer register encodings; `alvium_read`/`alvium_write` remap `REG_BCRM_V4L2` pseudo-addresses through `bcrm_addr`; `alvium_write_hshake` wraps BCRM writes with handshake polling; `alvium_get_hw_info` and `alvium_hw_init` are the main probe/runtime bring-up steps.
- Dependencies/integration: tightly coupled to V4L2 subdev, control, fwnode, runtime PM, regulator, and `v4l2-cci`/`regmap` helpers; DT endpoint data (`num_data_lanes`, `link_frequencies`) drives lane/clock programming; probe registers async subdev and media entity.
- Risks/study notes: visible logic issues include `alvium_set_ctrl_auto_exposure()` writing `REG_BCRM_WHITE_BALANCE_AUTO_RW` instead of `REG_BCRM_EXPOSURE_AUTO_RW`, `alvium_get_sharpness_params()` reading `REG_BCRM_BLACK_LEVEL_MAX_R` instead of sharpness max, `alvium_get_host_supp_csi_lanes()` reading the current-lane register instead of the supported-lanes inquiry register, `alvium_set_fmt()` overwriting sanitized `fmt->code` with the caller’s raw format, and `alvium_get_dt_data()` not releasing the endpoint handle on success; frame-rate units also look ambiguous (`set frame rate: ... us` while programming frame-rate registers).
