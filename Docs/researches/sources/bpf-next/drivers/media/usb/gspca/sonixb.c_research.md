# Research: sources/bpf-next/drivers/media/usb/gspca/sonixb.c

Source group: `group-002259-229523851956`
Grouped report: `Docs/researches/groups/group-002259-229523851956_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/sonixb.c`
Purpose: GSPCA subdriver for older Sonix SN9C10x/SN9C103 “bayer” bridges with multiple sensors. It programs bridge templates and sensor init vectors, exposes gain/exposure/brightness/flicker controls, parses frame headers, and runs exposure/gain autoadjustment.

- `struct sd` tracks optional controls, luminance state, header parser state, frame-drop/autogain delays, bridge type (`BRIDGE_101/102/103`), sensor type, and cached `reg11` for OV sensors.
- `sensor_data[]` is the main configuration table. Each sensor entry binds a bridge init template, sensor init vector, flags like `F_SIF`, and optional sensor I2C address. This drives both mode exposure and startup behavior.
- Mode tables `vga_mode[]` and `sif_mode[]` use `.priv` bits for resolution selection plus special flags `MODE_RAW` and `MODE_REDUCED_SIF`.
- Register access is split into direct bridge vendor control ops (`reg_r`, `reg_w`) and an 8-byte I2C/3-wire command format (`i2c_w`, `i2c_w_vector`).
- Control handlers are sensor-specific: `setbrightness()` targets different offset/gain registers depending on sensor family; `setgain()` includes oddities such as reversed TAS5110D bit ordering and OV7630’s skipped gain range; `setexposure()` contains several distinct formulas, including combined framerate/exposure programming for OV/PAS sensors.
- `sd_start()` copies a sensor-specific bridge template into a working register array, patches mode-dependent fields, initializes sensor registers, writes bridge geometry/compression/exposure-window registers, then reapplies runtime controls.
- `find_sof()` is a streaming parser for Sonix frame headers; `sd_pkt_scan()` uses it to finalize frames, read average luminance from header bytes, optionally drop unstable frames after exposure transitions, and start the next frame.
- `do_autogain()` chooses between coarse and finer exposure/gain helpers based on exposure range and sensor class, scaling desired luminance differently for SIF vs VGA sensors and optionally by brightness control.
- Integration role: standard GSPCA subdriver with optional interrupt-button handling and a large USB ID table encoding sensor/bridge pairs through `driver_info`.
- Risks/study notes: comments show substantial reverse engineering and sensor-specific quirks. The startup path mixes bridge and sensor clock/compression settings that may be mode-sensitive and under-documented. Header parsing and frame dropping are tightly coupled to undocumented per-frame metadata layout.
