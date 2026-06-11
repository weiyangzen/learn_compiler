## `sources/bpf-next/tools/testing/selftests/hid/tests/descriptors_wacom.py`
- Purpose: provides canned raw HID report descriptors for specific Wacom tablet models/firmware revisions used by HID selftests. The file is data-only; there are no test functions or parser helpers here.
- Important symbols: `wacom_pth660_v145`, `wacom_pth860_v145`, and `wacom_pth460_v105` are full byte arrays; `wacom_pth660_v150` and `wacom_pth860_v150` are derived by copying the `v145` arrays and patching one byte.
- Configuration details: the version bump comments are explicit: report ID `20`, usage `1014h`, report count changes from `13` to `15`, implemented by index patching (`[0x2CB]` for `pth660`, `[0x2CA]` for `pth860`).
- Dependencies/integration: only Python built-ins are used (`list.copy()`); these descriptors are clearly intended to be imported by other HID tests that need realistic tablet descriptors, including intentionally imperfect ones.
- Risks: the single-byte offset patches are brittle because they depend on exact array layout; many comments mark descriptor errata, so consumers must expect malformed-but-realistic descriptors; the huge literals are hard to review and easy to desynchronize from the annotated meaning.
- Study notes: the descriptors mix standard desktop/button usages with large vendor pages (`0xFF0D`), many report IDs, and both `Input` and `Feature` items. The file is best read as fixture data representing parser edge cases and firmware-version diffs, not as executable logic.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_apple_keyboard.py`
- Purpose: regression tests for `hid-apple`, focused on Fn-key handling and remapping behavior on an Apple wireless keyboard.
- Important symbols: `KERNEL_MODULE = base.KernelModule("apple", "hid-apple")` ties the suite to the kernel driver; `AppleKeyboard` extends `ArrayKeyboard` with a composite report descriptor and `default_reportID = 1`; `send_fn_state()` emits report ID `17` by setting vendor usage field `"0xff0003"`.
- Dependencies: imports generic keyboard helpers from `.test_keyboard`, `BusType` for Bluetooth VID/PID identity, `libevdev` for expected events, and `.base` for kernel-module/device harness support.
- Integration role: `TestAppleKeyboard` inherits `TestArrayKeyboard`, so it runs generic array-keyboard behavior plus Apple-specific Fn scenarios. The tests verify driver translation between raw `F4` and `KEY_ALL_APPLICATIONS`/`KEY_F4`, persistence of `KEY_FN`, ordering when Fn arrives before/after the function key, and an arrow-to-`KEY_PAGEUP` remap.
- Risks: the suite is tightly coupled to `hid-apple` event ordering and batching semantics from `next_sync_events()`; the raw vendor field name in `send_fn_state()` is opaque and descriptor-dependent; changes in driver policy could break these tests without any descriptor change.
- Study notes: this file is a good example of how the selftests layer models composite HID devices: a realistic descriptor, a tiny device wrapper that emits specific reports, then high-level assertions against translated evdev state.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_gamepad.py`
- Purpose: generic and device-specific HID gamepad/joystick tests covering buttons, analog sticks, hat switches, and one HID-BPF-adjusted joystick path.
- Important symbols: `BaseTest.TestGamepad` is the reusable test mixin; `send_initial_state()` primes absolute axes with an empty report; `assert_button()`, `_get_libevdev_abs_events()`, and `_test_joystick_press()` implement the common assertions. `SaitekGamepad`, `AsusGamepad`, and `RaptorMach2Joystick` are concrete device models.
- Dependencies: `.base_gamepad` supplies `BaseGamepad`, `JoystickGamepad`, and `AxisMapping`; `libevdev` is used for emitted-event checks; `pytest` provides parametrization and conditional skipping; `HidBpf` links the Raptor test to `FR-TEC__Raptor-Mach-2.bpf.o`.
- Integration role: `TestSaitekGamepad` and `TestAsusGamepad` validate parser/mapping behavior for large real-world descriptors; `TestRaptorMach2Joystick` validates behavior after HID-BPF translation using a raw hex-string descriptor plus explicit axis remapping (`right_stick` on `z`/`Rz`).
- Risks: button coverage assumes each device exposes enough buttons in `self.buttons`; hat-switch coverage only checks four cardinal values; the long vendor-heavy descriptors are hard to reason about locally; the BPF-backed test depends on an external object file not shown here.
- Study notes: `RaptorMach2Joystick.event()` multiplies hat values by `30`, showing a useful pattern where the wrapper normalizes a device’s raw descriptor units into the logical values expected by the shared tests.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_hid_core.py`
- Purpose: a targeted parser-stability test for `hid-core.c`, specifically collection-stack reallocation/overflow handling.
- Important symbols: `TestCollectionOverflow.create_device()` constructs one deeply nested mouse report descriptor with many repeated logical collections plus a feature/input tail; `test_rdesc()` intentionally contains no assertions.
- Dependencies: only `.base` and `logging` are used; the harness is `base.BaseTestCase.TestUhid`.
- Integration role: this is a crash/regression sentinel rather than a functional event test. The descriptor is fed to the kernel through the UHID test path to exercise parser internals.
- Risks: the test is explicitly negative-only: success means “no obvious crash,” not proof of correctness. If the parser bug becomes harder to trigger, this can pass silently. The descriptor itself is intentionally pathological and hard to maintain.
- Study notes: the comments point directly at the kernel change being guarded (“replace the collection tree pointers with indices”), so this file is best read as a minimized reproducer encoded as a selftest.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_ite_keyboard.py`
- Purpose: regression tests for `hid_ite`, especially the ITE WiFi-key quirk where only a null/release-style event is received from hardware.
- Important symbols: `KERNEL_MODULE = base.KernelModule("itetech", "hid_ite")`; `ITEKeyboard` extends `ArrayKeyboard` with a multi-application descriptor spanning keyboard, consumer control, wireless radio, vendor, and system-control reports; `event()` defaults `application` to `"Keyboard"`.
- Dependencies: reuses `ArrayKeyboard` and `TestArrayKeyboard` from `.test_keyboard`, `BusType` for USB identity, `libevdev` for expected-key assertions, and `.base` for the module/harness layer.
- Integration role: `TestITEKeyboard` inherits the generic array-keyboard test suite and adds `test_wifi_key()`, which injects raw report bytes `[0x03, 0x00]` and expects the kernel driver to synthesize `KEY_RFKILL` press and release.
- Risks: the quirk test bypasses report construction and hardcodes raw bytes, so it is tightly bound to report ID/layout; it also assumes both synthesized down/up transitions are present in the same retrieved event batch.
- Study notes: this file shows how vendor quirks are tested in this suite: preserve a realistic descriptor, then inject the broken raw signal exactly as firmware produces it and assert the driver-side repair.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_keyboard.py`
- Purpose: shared HID keyboard device models plus generic tests for plain bitfield keyboards, 6-key array keyboards, LED-capable keyboards, and a Primax descriptor-ordering quirk.
- Important symbols: `BaseKeyboard` manages persistent key state across reports; `create_array_report()` and `event()` are the main report-emission helpers. `PlainKeyboard` uses a wide bitfield descriptor; `ArrayKeyboard` models 6-key rollover and overrides `_create_report_data()`; `LEDKeyboard` adds output reports; `PrimaxKeyboard` encodes the “usage page set after local usages” quirk.
- Dependencies: `.base` provides `UHIDTestDevice`; `hidtools.hid`/`hidtools.hut.HUT` supply descriptor/report encoding and usage-name lookup; `libevdev` is used for event assertions.
- Integration role: this is the main keyboard test utility layer reused by Apple and ITE tests. `BaseTest.TestKeyboard` covers common press/release/modifier behavior; `TestPlainKeyboard`, `TestArrayKeyboard`, `TestLEDKeyboard`, and `TestPrimaxKeyboard` bind those tests to concrete descriptors and add variant-specific cases.
- Risks: key naming is string-driven and depends on exact HUT names; `ArrayKeyboard` overflow handling is encoded as six `"ErrorRollOver"` usages and validated only indirectly through “no events”; `InvalidHIDCommunication` is defined but unused in this file.
- Study notes: the key state machine matters. `_update_key_state()` marks previously pressed keys as released unless re-present in the next call, which is why callers must always send the full current key set. `ArrayKeyboard` also strips modifier usages into dedicated bits before filling the 6-entry array.

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_mouse.py`
- Purpose: shared HID mouse device models plus tests for buttons, relative motion, vertical/horizontal wheels, resolution multipliers, split-report devices, and malformed descriptors.
- Important symbols: `BaseMouse` tracks button state and synthesizes `MouseData`; `ButtonMouse`, `WheelMouse`, and `TwoWheelMouse` progressively add capabilities. `MIDongleMIWirelessMouse` emits two reports per logical event. `ResolutionMultiplierMouse` and `ResolutionMultiplierHWheelMouse` simulate feature-report negotiation via `set_report()`. `BadReportDescriptorMouse` is a malformed syzbot-style descriptor test double.
- Dependencies: `.base` provides the UHID harness; `hidtools.hid` and `hidtools.util` are used for report encoding/range handling; `libevdev` and `pytest` drive expectations and conditional skips; `BusType` identifies specific devices.
- Integration role: `BaseTest.TestMouse` is the reusable behavioral suite. Specialized test classes layer on wheel/high-resolution behavior, split-frame handling (`TestMiMouse.assertInputEvents()`), and feature-negotiation failures (`BadResolutionMultiplierMouse`).
- Risks: high-resolution wheel tests are kernel-capability-sensitive and branch on detected evdev support; multiplier feature expectations are hardcoded from descriptor knowledge instead of parsed from the descriptor; `BadReportDescriptorMouse.get_evdev()` deliberately returns a fake string sentinel, which is a harness hack rather than a normal device contract.
- Study notes: this file is the clearest view of how the selftest framework simulates host-device control traffic, not just input traffic. `set_report()` is used to model kernel-issued feature writes, and the multiplier tests verify both negotiated scaling state and resulting evdev event granularity.
