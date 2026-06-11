# Research: sources/bpf-next/drivers/hid/hid-samsung.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-samsung.c`
- Purpose: collection of Samsung-specific HID fixes: IR remote descriptor repair plus custom input remapping for several keyboards, gamepads, action mouse, and universal keyboard variants.
- Key pieces: `samsung_irda_report_fixup()`, multiple `*_input_mapping()` helpers, dispatcher `samsung_input_mapping()`, and `samsung_probe()` logic that forces `HIDDEV` for one 184-byte IR descriptor variant.
- Dependencies/integration: mixes USB- and Bluetooth-matched IDs from `hid-ids.h`; uses HID input mapping hooks to override consumer/keyboard/button usages with Linux keycodes and BT trigger-happy codes.
- Risks/study notes: heavily hardcoded descriptor signatures and usage IDs; some mappings use raw numeric keycodes (`0x2bd`, `0x2f5` etc.) rather than named constants, which is ABI-relevant but harder to audit. The near-duplicated keyboard vs universal-keyboard mapping paths are the main reading hotspot.
