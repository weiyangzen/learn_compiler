# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_usb_crash.py

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_usb_crash.py`
- Purpose: negative-stability test ensuring UHID-emulated USB devices do not crash kernel HID/USB drivers that incorrectly assume backing USB internals exist.
- Important symbols: `USBDev` provides a minimal mouse report descriptor, overrides `is_ready()` to skip udev waiting, and overrides `get_evdev()` because no evdev node is expected.
- Test flow: `TestUSBDevice.new_uhdev` consumes a generated `usbVidPid` fixture, loads the relevant module, and instantiates a BUS_USB UHID device; `test_creation()` is intentionally empty because the real assertion is “kernel did not crash / taint checks stayed clean”.
- Dependencies: local `base` framework, `pytest`, kernel-module loading support, and external fixture generation mentioned in comments.
- Integration role: complements functional HID tests by probing driver robustness across many VID/PID/module combinations without needing per-device behavioral assertions.
- Risks: coverage is shallow by design; it does not verify input behavior, only crash absence, and relies on external fixtures plus the broader harness’s taint/crash detection.
