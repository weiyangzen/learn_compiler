# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_gamepad.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_gamepad.py`
- Purpose: generic and device-specific HID gamepad/joystick tests covering buttons, analog sticks, hat switches, and one HID-BPF-adjusted joystick path.
- Important symbols: `BaseTest.TestGamepad` is the reusable test mixin; `send_initial_state()` primes absolute axes with an empty report; `assert_button()`, `_get_libevdev_abs_events()`, and `_test_joystick_press()` implement the common assertions. `SaitekGamepad`, `AsusGamepad`, and `RaptorMach2Joystick` are concrete device models.
- Dependencies: `.base_gamepad` supplies `BaseGamepad`, `JoystickGamepad`, and `AxisMapping`; `libevdev` is used for emitted-event checks; `pytest` provides parametrization and conditional skipping; `HidBpf` links the Raptor test to `FR-TEC__Raptor-Mach-2.bpf.o`.
- Integration role: `TestSaitekGamepad` and `TestAsusGamepad` validate parser/mapping behavior for large real-world descriptors; `TestRaptorMach2Joystick` validates behavior after HID-BPF translation using a raw hex-string descriptor plus explicit axis remapping (`right_stick` on `z`/`Rz`).
- Risks: button coverage assumes each device exposes enough buttons in `self.buttons`; hat-switch coverage only checks four cardinal values; the long vendor-heavy descriptors are hard to reason about locally; the BPF-backed test depends on an external object file not shown here.
- Study notes: `RaptorMach2Joystick.event()` multiplies hat values by `30`, showing a useful pattern where the wrapper normalizes a device’s raw descriptor units into the logical values expected by the shared tests.
