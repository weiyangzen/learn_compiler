# Research: sources/bpf-next/drivers/hid/hid-multitouch.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-multitouch.c`
- Purpose: the generic Linux HID multitouch driver for many touchscreens/touchpads, with large device-class and quirk tables plus custom report parsing.
- Important symbols/configuration: `MT_QUIRK_*` flags, `struct mt_class`, per-application state in `struct mt_application`, per-contact field binding in `struct mt_usages`, report metadata in `struct mt_report_data`, and per-device state in `struct mt_device`.
- Dependencies: HID core, input-mt, timers, sysfs, PM callbacks, and `hid-haptic.h` for haptic touchpad extensions.
- Integration role: probe chooses a class from `mt_devices[]`, forces HID quirks (`NO_INPUT_SYNC`, `INPUT_PER_APP`, sometimes `MULTI_INPUT`), parses reports into internal structures, sets feature reports via `mt_set_modes()`, and then owns the touch event/report pipeline through `input_mapping`, `event`, and `report` callbacks.
- Behavior notes: the driver distinguishes HID applications/reports, binds raw HID fields to logical contact slots, computes slot numbers via multiple policies, supports sticky-finger timeout recovery, allows runtime quirk overrides via sysfs `quirks`, and includes device-specific fixes such as Goodix descriptor patching and Yoga Book 9i report filtering/naming.
- Risks: this file is highly stateful and concurrency-sensitive (`mt_io_flags`, timer-driven releases, report aggregation across packets); behavior depends heavily on class/quirk combinations; the `quirks` sysfs knob can radically change runtime semantics; many code paths rely on pointer-identity defaults (`DEFAULT_ZERO/TRUE/FALSE`) rather than explicit validity flags.
- Study notes: the clean way to read it is `probe/class selection -> input mapping/build field bindings -> raw HID event capture -> report-time frame assembly -> slot processing -> input sync`. The large VID/PID table mainly selects quirk presets, not separate implementations.
