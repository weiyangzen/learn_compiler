# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_wacom_generic.py

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_wacom_generic.py`
- Purpose: exercises the Wacom driver’s generic HID-descriptor-driven path for devices not hardcoded in the driver table, including pen, pad, and multitouch behavior.
- Important symbols: `ProximityState`, `Buttons`, `ToolID`, and `PhysRange` model stylus/report metadata; `BaseTablet` builds reports, heartbeat reports, pad reports, and feature-report offset replies over `base.UHIDTestDevice`.
- Descriptor-backed devices: `OpaqueTablet`, `OpaqueCTLTablet`, and `PTHX60_Pen` are reusable emulated devices; `PTHX60_Devices` selects descriptor variants imported from `.descriptors_wacom`.
- Test harness: `BaseTest.TestTablet` adds event-sync assertions, HID-usage walking, and descriptor physical-range validation; derived tests check basic pen lifecycle, pointer/direct properties, stylus buttons, spurious heartbeat suppression, pad-ring sync behavior, and multitouch confidence semantics.
- Multitouch coverage: `TestDTH2452Tablet` mixes in `test_multitouch.BaseTest.TestMultitouch` and validates slot/tracking-ID handling across confidence loss/gain timelines, including the special case where contact ID 0 is still valid.
- Dependencies: `.descriptors_wacom`, `.test_multitouch`, `hidtools.hut.HUT`, `hidtools.hid.HidUnit`, `attr`, `libevdev`, `pytest`, and local `base`.
- Integration role: bridges raw HID descriptor definitions to expected evdev behavior, and explicitly locks down Wacom-specific naming, unit metadata, vendor usages, and generic driver interpretation.
- Risks: behavior is highly descriptor-sensitive; tests encode driver-specific assumptions like name decoration and ring rotation offsets; one descriptor-physical test is explicitly `xfail` for known errata, so not all descriptor issues are blockers.
- Study notes: start with `BaseTablet.create_report()` and `BaseTest.TestTablet.test_descriptor_physicals()`, then compare `Opaque*` fixtures versus the PTHX60 and DTH2452 specializations.
