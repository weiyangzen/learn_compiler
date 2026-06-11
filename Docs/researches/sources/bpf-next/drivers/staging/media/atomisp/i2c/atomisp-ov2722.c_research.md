# Research: sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-ov2722.c

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-ov2722.c`
- Purpose: V4L2 I2C subdevice driver for the OmniVision OV2722/OV2720 raw sensor, handling register I/O, power sequencing, format selection, exposure control, streaming, probe/remove, and AtomISP/GMIN platform hookup.
- Important symbols/configuration: `ov2722_read_reg` / `ov2722_write_reg` implement 16-bit-address sensor access; `ov2722_write_reg_array` batches consecutive register writes from `struct ov2722_reg` tables; `__ov2722_set_exposure` programs VTS/HTS, coarse integration, analog gain, and per-channel digital gain; `ov2722_controls` exposes `V4L2_CID_EXPOSURE_ABSOLUTE` and read-only `V4L2_CID_LINK_FREQ`; `ov2722_ops` wires core/video/pad/sensor ops.
- Dependencies: relies on `ov2722.h` register tables and device structs, AtomISP private ioctl `ATOMISP_IOC_S_EXPOSURE`, V4L2 subdev/control APIs, and `camera_sensor_platform_data` callbacks (`v1p8_ctrl`, `v2p8_ctrl`, `gpio*`, `flisclk_ctrl`, `csi_cfg`) from GMIN/platform code.
- Integration role: this is the sensor-facing edge of the AtomISP stack. `ov2722_probe()` creates the subdev, asks `gmin_camera_platform_data()` for board wiring, validates the sensor with `ov2722_s_config()`, then registers through `atomisp_register_i2c_module()`. Runtime operations feed mode timing and link frequency back into the media pipeline.
- Risks and study notes: `set_fmt()` reports `MEDIA_BUS_FMT_SGRBG10_1X10` while `get_fmt()` / `enum_mbus_code()` return `MEDIA_BUS_FMT_SBGGR10_1X10`, so Bayer order/caps look inconsistent in this file; `ov2722_detect()` ignores read errors before checking IDs; `ov2722_read_reg()` has a 32-bit case but stores into `u16 *val`, so any 32-bit read would truncate; global `ov2722_res` / `N_RES` are shared state rather than per-device; the driver is retry-heavy around startup because sensor bring-up is timing-sensitive.
