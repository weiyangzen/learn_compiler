# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_apple_keyboard.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_apple_keyboard.py`
- Purpose: regression tests for `hid-apple`, focused on Fn-key handling and remapping behavior on an Apple wireless keyboard.
- Important symbols: `KERNEL_MODULE = base.KernelModule("apple", "hid-apple")` ties the suite to the kernel driver; `AppleKeyboard` extends `ArrayKeyboard` with a composite report descriptor and `default_reportID = 1`; `send_fn_state()` emits report ID `17` by setting vendor usage field `"0xff0003"`.
- Dependencies: imports generic keyboard helpers from `.test_keyboard`, `BusType` for Bluetooth VID/PID identity, `libevdev` for expected events, and `.base` for kernel-module/device harness support.
- Integration role: `TestAppleKeyboard` inherits `TestArrayKeyboard`, so it runs generic array-keyboard behavior plus Apple-specific Fn scenarios. The tests verify driver translation between raw `F4` and `KEY_ALL_APPLICATIONS`/`KEY_F4`, persistence of `KEY_FN`, ordering when Fn arrives before/after the function key, and an arrow-to-`KEY_PAGEUP` remap.
- Risks: the suite is tightly coupled to `hid-apple` event ordering and batching semantics from `next_sync_events()`; the raw vendor field name in `send_fn_state()` is opaque and descriptor-dependent; changes in driver policy could break these tests without any descriptor change.
- Study notes: this file is a good example of how the selftests layer models composite HID devices: a realistic descriptor, a tiny device wrapper that emits specific reports, then high-level assertions against translated evdev state.
