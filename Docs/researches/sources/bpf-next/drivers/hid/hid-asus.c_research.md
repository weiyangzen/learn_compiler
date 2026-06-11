# Research: sources/bpf-next/drivers/hid/hid-asus.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-asus.c`
- Purpose: Large vendor HID driver for assorted Asus keyboards, touchpads, batteries, Fn-lock, keyboard backlight, descriptor fixups, and several model-specific raw-event quirks.
- Important symbols/config: `struct asus_drvdata` is central state; quirk bits (`QUIRK_*`) drive nearly every path; touchpad geometry comes from `struct asus_touchpad_info`; report IDs like `FEATURE_KBD_REPORT_ID`, `INPUT_REPORT_ID`, and battery report `0x03` are device protocol anchors.
- Dependencies: HID/input/MT/power-supply/LED subsystems, USB and DMI helpers, Asus WMI hooks (`asus_wmi_evaluate_method`, `asus_hid_event`, listener registration) declared outside this file, and hid-core callbacks `report_fixup`, `input_mapping`, `input_configured`, `raw_event`, `resume/reset_resume`.
- Integration role: `probe` sets quirks from the ID table and runtime detection, optionally enables `HID_QUIRK_MULTI_INPUT`, parses descriptors, starts HW, runs Asus handshake/init reports, registers backlight/battery helpers, and names/configures input devices; raw events are used for multitouch parsing, battery notifications, fan-key WMI forwarding, and filtering spurious packets.
- Risks/study notes: many behaviors depend on exact report bytes and DMI/interface-number checks, so regressions are likely from descriptor/protocol drift; several init paths intentionally warn instead of failing, which preserves basic input but can mask partial feature loss; trace `asus_report_fixup`, `asus_probe`, and `asus_raw_event` together when studying a specific device family.
