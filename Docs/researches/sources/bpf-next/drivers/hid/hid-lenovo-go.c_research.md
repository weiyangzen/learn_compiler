# Research: sources/bpf-next/drivers/hid/hid-lenovo-go.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-lenovo-go.c`
- Purpose: broader Legion Go series configuration driver for the original/Go2 gamepads, exposing controller, dongle, MCU, touchpad, calibration, DPI, OS-mode, and RGB controls through sysfs plus an RGB multicolor LED device.
- Important symbols: global static `drvdata` (`struct hid_go_cfg`); `command_report` with explicit `report_id/id/cmd/sub_cmd/device_type`; `hid_go_raw_event()` intercepts only packets from endpoint `0x83` and forwards all others back into `hid_input_report()`; `mcu_property_out()` is the synchronous output-report transport; large macro set generates sysfs files for left/right handles, MCU, dongle, touchpad, and RGB; `cfg_setup()` preloads version info via delayed work.
- Dependencies: HID core with `HID_QUIRK_INPUT_PER_APP | HID_QUIRK_MULTI_INPUT`, USB endpoint routing, completions, sysfs, multicolor LEDs, raw/output reports.
- Integration role: mixes generic HID input with a proprietary control/configuration channel; non-config reports are re-injected into HID input processing so normal input keeps working.
- Risks: same single-global-`drvdata` limitation as `hid-lenovo-go-s.c`; `mcu_property_out()` also discards timeout/error state after waiting and returns `0`; some sysfs attribute definitions appear inconsistent with intent, e.g. `imu_enabled_right` uses `FEATURE_IMU_BYPASS`, `reset_tx_dongle` is declared read-only despite “reset” naming, and `reset_right` targets `LEFT_CONTROLLER`; RGB speed inversion is described as normalization but stored/displayed asymmetrically.
- Study notes: this file is primarily a proprietary command protocol wrapper; the calibration sysfs paths are write-only triggers plus separate status reads, and the endpoint-based split is key to understanding why generic input still works.
