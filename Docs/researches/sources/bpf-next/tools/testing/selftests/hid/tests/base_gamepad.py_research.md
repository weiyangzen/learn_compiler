# Research: sources/bpf-next/tools/testing/selftests/hid/tests/base_gamepad.py

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/base_gamepad.py`
- Purpose: reusable Python model for synthetic gamepad/joystick devices, translating HID report fields into evdev expectations and generating reports/events with remembered state.
- Important symbols/config: `InvalidHIDCommunication`, `AxisMapping`, `BaseGamepad`, `JoystickGamepad`, `buttons_map`, `axes_map`, and `create_report()/event()`.
- Integration/risk/study: sits above `BaseDevice` and below specific gamepad tests, turning semantic inputs like button maps or stick coordinates into HID reports. Useful study point: state persistence is intentional, so unspecified fields remain at prior values unless explicitly overwritten.
