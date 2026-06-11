# Research: sources/bpf-next/drivers/media/usb/gspca/sonixj.c

Source group: `group-002260-e200151ae9d9`
Grouped report: `Docs/researches/groups/group-002260-e200151ae9d9_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/sonixj.c`
This is a full GSPCA subdriver for Sonix JPEG bridges (`sn9c102p/105/110/120`) with many sensor variants. `struct sd` extends `gspca_dev` with V4L2 controls, cached bridge/sensor state, JPEG quality state, autogain/exposure bookkeeping, workqueue state, and a prebuilt JPEG header. The file is dominated by hard-coded bridge register templates (`sn_*` arrays), per-sensor init/param I2C scripts (`*_sensor_init`, `*_sensor_param1`), gamma tables, and USB device IDs.

Important runtime pieces are the USB/I2C helpers (`reg_r`, `reg_w1`, `reg_w`, `i2c_w1`, `i2c_w8`, `i2c_r`), sensor probe helpers (`mi0360_probe`, `ov7630_probe`, `ov7648_probe`, `po2030n_probe`, `hv7131r_probe`), V4L2 control plumbing (`sd_init_controls`, `sd_s_ctrl`, setters like `setbrightness`, `setgamma`, `setfreq`), stream lifecycle (`sd_init`, `sd_start`, `sd_stopN`, `sd_stop0`), and the JPEG packet parser (`sd_pkt_scan`). Integration is through `sd_desc`, `device_table`, `gspca_dev_probe`, and optional input-event support via `sd_int_pkt_scan`.

Dependencies are Linux USB/V4L2/input APIs plus GSPCA core helpers from `gspca.h` and JPEG header/quantization helpers from `jpeg.h`. The driver relies heavily on `gspca_dev->usb_buf`, `usb_lock`, frame assembly helpers, and generic autoexposure support (`gspca_expo_autogain`).

Risks and study notes: the file has many magic register values, sensor-specific quirks, and explicit `fixme` comments. `sd_pkt_scan` assumes at most one frame marker per packet and mutates JPEG quality asynchronously through a workqueue. Sensor detection can override the sensor selected from `driver_info`, so probe path and start path must be read together. Autogain/exposure logic varies significantly per sensor, so behavior is table-driven but not uniform.
