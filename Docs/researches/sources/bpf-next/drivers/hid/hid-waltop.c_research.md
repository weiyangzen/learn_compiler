# Research: sources/bpf-next/drivers/hid/hid-waltop.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-waltop.c`
- Purpose: HID quirk driver for several Waltop tablets whose stock report descriptors are invalid or incomplete; it replaces descriptors and patches incoming pen data.
- Important symbols: `*_RDESC_ORIG_SIZE` guards ensure fixups only apply to known firmware layouts; `slim_tablet_*`, `q_pad_rdesc_fixed`, `pid_0038_rdesc_fixed`, `media_tablet_*`, and `sirius_battery_free_tablet_rdesc_fixed` are full replacement descriptors.
- Runtime behavior: `waltop_report_fixup()` switches on `hdev->product` and swaps descriptor/size only on exact original length matches. `waltop_raw_event()` zeroes pen pressure when barrel buttons are active and remaps Sirius tilt bytes through `tilt_to_radians[]`, including Y-axis inversion.
- Dependencies: Linux HID core/module APIs plus USB IDs from `hid-ids.h`; no custom transport logic.
- Integration role: Pure quirk layer registered via `hid_driver.report_fixup` and `.raw_event`; it lets generic HID/input stack handle corrected reports after driver-specific cleanup.
- Risks/study notes: Hard-coded descriptors are firmware-shape dependent, so unnoticed descriptor revisions will silently fall back to broken generic parsing. The tilt conversion is heuristic and clamps at 60 degrees; correctness depends on user-space expecting the HID-standard tilt range.
