# Research: sources/bpf-next/drivers/hid/hid-xiaomi.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-xiaomi.c`
- Purpose: Minimal report-descriptor fixup for the Xiaomi Mi Silent Mouse so side buttons become visible.
- Important symbols: `MI_SILENT_MOUSE_ORIG_RDESC_LENGTH` guards the fixup; `mi_silent_mouse_rdesc_fixed[]` differs from stock by changing button `Usage Maximum` from 3 to 5; `xiaomi_report_fixup()` swaps in the replacement descriptor.
- Dependencies: HID core and USB IDs from `hid-ids.h`; Bluetooth transport matching via `HID_BLUETOOTH_DEVICE`.
- Integration role: Pure descriptor quirk driver with no custom event handling; once fixed, generic HID input mapping should expose the extra buttons.
- Risks: Fixup is length-based and product-specific only; firmware variants with different descriptor lengths will bypass it. The driver assumes the rest of the descriptor is valid enough to reuse unchanged.
- Study notes: Small example of the common HID-quark pattern: exact descriptor match, full replacement array, no runtime state.
