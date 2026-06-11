# Research: sources/bpf-next/tools/testing/selftests/hid/tests/base.py

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/base.py`
- Purpose: high-level Python test framework for HID selftests built on `hidtools`, `libevdev`, and pytest; defines standard application matching, UHID test device wrappers, kernel module/HID-BPF loaders, and reusable test fixtures/assertions.
- Important symbols/config: `application_matches`, `UHIDTestDevice`, dataclasses `HidBpf`/`KernelModule`, `BaseTestCase.TestUhid`, `load_hid_bpfs()/unload_hid_bpfs()`, `HIDTestUdevRule`, and `check_taint` which asserts tests do not change `/proc/sys/kernel/tainted`.
- Integration/risk/study: central integration point for Python HID suites, bridging userland hidtools with kernel udev/HID-BPF behavior. The udev rule lifecycle is deliberately refcounted across nested fixtures; that subtle session/test layering is important to understand before changing setup behavior.
