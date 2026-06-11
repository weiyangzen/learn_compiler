# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_ite_keyboard.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_ite_keyboard.py`
- Purpose: regression tests for `hid_ite`, especially the ITE WiFi-key quirk where only a null/release-style event is received from hardware.
- Important symbols: `KERNEL_MODULE = base.KernelModule("itetech", "hid_ite")`; `ITEKeyboard` extends `ArrayKeyboard` with a multi-application descriptor spanning keyboard, consumer control, wireless radio, vendor, and system-control reports; `event()` defaults `application` to `"Keyboard"`.
- Dependencies: reuses `ArrayKeyboard` and `TestArrayKeyboard` from `.test_keyboard`, `BusType` for USB identity, `libevdev` for expected-key assertions, and `.base` for the module/harness layer.
- Integration role: `TestITEKeyboard` inherits the generic array-keyboard test suite and adds `test_wifi_key()`, which injects raw report bytes `[0x03, 0x00]` and expects the kernel driver to synthesize `KEY_RFKILL` press and release.
- Risks: the quirk test bypasses report construction and hardcodes raw bytes, so it is tightly bound to report ID/layout; it also assumes both synthesized down/up transitions are present in the same retrieved event batch.
- Study notes: this file shows how vendor quirks are tested in this suite: preserve a realistic descriptor, then inject the broken raw signal exactly as firmware produces it and assert the driver-side repair.
