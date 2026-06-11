# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_keyboard.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_keyboard.py`
- Purpose: shared HID keyboard device models plus generic tests for plain bitfield keyboards, 6-key array keyboards, LED-capable keyboards, and a Primax descriptor-ordering quirk.
- Important symbols: `BaseKeyboard` manages persistent key state across reports; `create_array_report()` and `event()` are the main report-emission helpers. `PlainKeyboard` uses a wide bitfield descriptor; `ArrayKeyboard` models 6-key rollover and overrides `_create_report_data()`; `LEDKeyboard` adds output reports; `PrimaxKeyboard` encodes the “usage page set after local usages” quirk.
- Dependencies: `.base` provides `UHIDTestDevice`; `hidtools.hid`/`hidtools.hut.HUT` supply descriptor/report encoding and usage-name lookup; `libevdev` is used for event assertions.
- Integration role: this is the main keyboard test utility layer reused by Apple and ITE tests. `BaseTest.TestKeyboard` covers common press/release/modifier behavior; `TestPlainKeyboard`, `TestArrayKeyboard`, `TestLEDKeyboard`, and `TestPrimaxKeyboard` bind those tests to concrete descriptors and add variant-specific cases.
- Risks: key naming is string-driven and depends on exact HUT names; `ArrayKeyboard` overflow handling is encoded as six `"ErrorRollOver"` usages and validated only indirectly through “no events”; `InvalidHIDCommunication` is defined but unused in this file.
- Study notes: the key state machine matters. `_update_key_state()` marks previously pressed keys as released unless re-present in the next call, which is why callers must always send the full current key set. `ArrayKeyboard` also strips modifier usages into dedicated bits before filling the 6-entry array.
