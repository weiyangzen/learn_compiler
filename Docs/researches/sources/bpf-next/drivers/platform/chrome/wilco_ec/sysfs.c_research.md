# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/sysfs.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/sysfs.c`
- Purpose: exposes selected Wilco EC controls and informational strings via platform sysfs attributes.
- Important symbols: write-only `boot_on_ac`; read-only `version`, `build_revision`, `build_date`, `model_number`; read-write `usb_charge`; helper `get_info()` issues command `0x38` with sub-op values.
- Dependencies/config: Wilco mailbox API and sysfs helpers.
- Integration role: attached by the core driver to the core device’s kobject, giving stable platform sysfs ABI.
- Risks: several command structs have reserved bytes that must stay zeroed; attribute semantics are simple 0/1 toggles or fixed-width 9-byte strings; failures are mapped mostly to generic `-EIO`.
- Study notes: unlike `properties.c`, this file uses legacy mailbox messages directly for each user-facing knob.
