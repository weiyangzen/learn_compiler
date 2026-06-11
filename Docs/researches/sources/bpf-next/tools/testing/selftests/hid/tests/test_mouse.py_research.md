# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_mouse.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_mouse.py`
- Purpose: shared HID mouse device models plus tests for buttons, relative motion, vertical/horizontal wheels, resolution multipliers, split-report devices, and malformed descriptors.
- Important symbols: `BaseMouse` tracks button state and synthesizes `MouseData`; `ButtonMouse`, `WheelMouse`, and `TwoWheelMouse` progressively add capabilities. `MIDongleMIWirelessMouse` emits two reports per logical event. `ResolutionMultiplierMouse` and `ResolutionMultiplierHWheelMouse` simulate feature-report negotiation via `set_report()`. `BadReportDescriptorMouse` is a malformed syzbot-style descriptor test double.
- Dependencies: `.base` provides the UHID harness; `hidtools.hid` and `hidtools.util` are used for report encoding/range handling; `libevdev` and `pytest` drive expectations and conditional skips; `BusType` identifies specific devices.
- Integration role: `BaseTest.TestMouse` is the reusable behavioral suite. Specialized test classes layer on wheel/high-resolution behavior, split-frame handling (`TestMiMouse.assertInputEvents()`), and feature-negotiation failures (`BadResolutionMultiplierMouse`).
- Risks: high-resolution wheel tests are kernel-capability-sensitive and branch on detected evdev support; multiplier feature expectations are hardcoded from descriptor knowledge instead of parsed from the descriptor; `BadReportDescriptorMouse.get_evdev()` deliberately returns a fake string sentinel, which is a harness hack rather than a normal device contract.
- Study notes: this file is the clearest view of how the selftest framework simulates host-device control traffic, not just input traffic. `set_report()` is used to model kernel-issued feature writes, and the multiplier tests verify both negotiated scaling state and resulting evdev event granularity.
