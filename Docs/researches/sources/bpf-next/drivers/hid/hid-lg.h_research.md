# Research: sources/bpf-next/drivers/hid/hid-lg.h

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg.h`
- Purpose: small shared header for Logitech HID subdrivers.
- Important symbols/config: `struct lg_drv_data` carries driver quirk bits plus a generic `device_props` pointer used by specialized backends such as `hid-lg4ff.c`. It declares `lgff_init()`, `lg2ff_init()`, and `lg3ff_init()` behind Kconfig guards, with stub fallbacks returning `-1`.
- Dependencies: depends on `struct hid_device` being visible to consumers; actual implementations live in separate compilation units.
- Integration role: this is the common ABI between `hid-lg.c` and the force-feedback helper files. `device_props` is the extension hook used for wheel-specific state.
- Risks: `device_props` is untyped `void *`, so correctness depends on the caller matching the active backend; stub return values mean probe paths must already gate features on config/quirks.
- Study notes: tiny file, but important because it defines the ownership model for Logitech private state across modules.
