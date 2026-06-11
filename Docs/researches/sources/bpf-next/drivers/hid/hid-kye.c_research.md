# Research: sources/bpf-next/drivers/hid/hid-kye.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-kye.c`
- Purpose: large quirk/fixup driver for many Kye/Genius devices, especially tablets with broken descriptors and a few mice/keyboards with malformed consumer or button reports.
- Important symbols: many static replacement descriptors (`*_control_rdesc`, `kye_tablet_rdesc`, `kye_tablet_mouse_rdesc`); `kye_tablets_info[]` parameterizes tablet logical/physical extents, units, mouse presence, and optional control report; `kye_consumer_control_fixup()` clamps bad usage maxima; `kye_tablet_fixup()` rebuilds tablet descriptors from the parameter table; `kye_tablet_enable()` sends feature report ID 5 magic values to switch tablets into absolute mode.
- Dependencies: HID report-fixup path, feature report access, unaligned helpers, and normal HID startup/open.
- Integration role: converts several non-compliant devices into usable generic HID tablets/mice/keyboards by rebuilding descriptors and, for tablets, sending an enable sequence after startup.
- Risks: descriptor surgery is offset-based and tightly coupled to the baked templates; `kye_tablet_enable()` depends on undocumented magic feature values; adding new tablet IDs requires a correct `kye_tablet_info` entry or probe-time failure/logging occurs.
- Study notes: this file is effectively a small descriptor database; the `TODO` comment shows remaining unsupported battery/sleep behavior for some tablet models.
