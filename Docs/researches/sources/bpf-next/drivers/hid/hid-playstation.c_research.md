# Research: sources/bpf-next/drivers/hid/hid-playstation.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-playstation.c`
- Purpose: full-featured HID driver for Sony DualShock 4 and DualSense controllers, covering gamepad input, motion sensors, multitouch touchpad, rumble, LEDs/lightbars, battery reporting, headset jack state, and firmware/hardware metadata.
- Important symbols/config: `struct ps_device` is the base abstraction with battery state, MAC identity, version fields, and per-device `parse_report/remove` callbacks. `struct dualsense` and `struct dualshock4` embed transport-specific output workers, calibration data, LED state, and input devices. Large sets of packed input/output/feature report structs define the on-wire ABI; CRC32 validation/signing uses per-report seeds for BT traffic.
- Dependencies/integration: registers multiple `input_dev`s per controller (`gamepad`, `sensors`, `touchpad`, and USB-only `jack` for DualSense), a `power_supply`, sysfs `firmware_version`/`hardware_version`, multicolor or per-channel LEDs, and force feedback. Global `ps_devices_list` plus MAC addresses reject duplicate BT+USB views of the same physical controller; `ida` assigns player IDs used for LED defaults.
- Risks/study notes: this file is transport- and firmware-sensitive. Report parsing, calibration retrieval, and output behavior all branch on USB vs Bluetooth and product variants; malformed clone devices are partly defended by denominator sanity checks and BT CRC verification. The DS4 dongle path has an extra hotplug/calibration state machine and retries feature-report reads because hidraw users can race feature traffic.
