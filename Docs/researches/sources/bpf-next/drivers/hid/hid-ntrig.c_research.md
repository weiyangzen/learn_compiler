# Research: sources/bpf-next/drivers/hid/hid-ntrig.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-ntrig.c`
- Purpose: custom HID driver for N-Trig touchscreens, handling pen vs touch, multitouch grouping, duplicate usages, and tunable activation/deactivation filtering.
- Important symbols/configuration: module params (`min_width`, `min_height`, `activate_slack`, `deactivate_slack`, `activation_width`, `activation_height`), `struct ntrig_data`, sysfs attributes mirroring those thresholds, and the multitouch state machine inside `ntrig_event()`.
- Dependencies: HID core, USB control transfers for firmware-version query, `usbhid`, sysfs, and input-mt helpers.
- Integration role: probe optionally adds `HID_QUIRK_MULTI_INPUT|HID_QUIRK_NO_INIT_REPORTS`, starts HID input, validates/repairs feature-report “mode”, publishes firmware version, and exports tuning knobs through sysfs. Runtime event handling filters raw touch contacts and emits both single-touch emulation and MT events.
- Behavior notes: `field->physical` is used to distinguish pen/single-touch paths from logical multitouch collections; vendor usages `0xff000001` and `0xff000002` delimit MT groups and contact footers; activation/deactivation slack delays touch transitions to reduce false contacts.
- Risks: parsing relies on undocumented vendor-specific footer semantics and exact report ordering; tuning parameters strongly affect behavior and can leave touch stuck or overly filtered; mode handling is non-obvious and tied to specific feature-report IDs.
- Study notes: the key reading target is `ntrig_event()`: it collects per-contact fields, interprets the footer, updates the activation state machine, and decides when to emit BTN_TOUCH / `input_mt_sync()` events.
