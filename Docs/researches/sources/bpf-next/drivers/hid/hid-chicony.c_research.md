# Research: sources/bpf-next/drivers/hid/hid-chicony.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-chicony.c`
- Purpose: Handles Chicony vendor usages, a wireless-radio control report that should emit `KEY_RFKILL`, and an Acer Switch 12 descriptor overflow bug.
- Important symbols/config: `CH_WIRELESS_CTL_REPORT_ID` is treated specially in `ch_report_wireless`; `ch_input_mapping` maps Microsoft-vendor usages to buttons and brightness/WLAN/camera keys; `ch_switch12_report_fixup` clamps usage/logical maxima from `0x7fff` to `0x2fff`.
- Dependencies: USB-only probe path, `HID_QUIRK_INPUT_PER_APP`, hid-core `raw_event` and `input_mapping`.
- Integration role: `probe` forces per-application input splitting, parses, and starts; `raw_event` converts a vendor wireless-control report into a synthetic RFKill key press/release pair.
- Risks/study notes: report fixup applies only on interface 1 for one product; raw-event path assumes `report->field[0]->hidinput->input` exists, so malformed descriptor changes could break the synthetic event path.
