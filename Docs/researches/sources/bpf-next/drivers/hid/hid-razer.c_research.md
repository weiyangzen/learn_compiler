# Research: sources/bpf-next/drivers/hid/hid-razer.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-razer.c`
Purpose: BlackWidow-specific HID driver that remaps five macro usages to Linux `KEY_MACRO*` codes and sends a feature report to enable macro keys on a particular interface.

Important symbols/configuration: module parameter `macro_key_remapping` gates `razer_input_mapping()`; `blackwidow_init` is the 91-byte enable payload sent from `razer_probe()` when `hdev->type == HID_TYPE_USBMOUSE`; supported IDs are three BlackWidow variants. Dependencies are HID input mapping helpers and raw feature-report submission via `hid_hw_raw_request()`.

Integration role and risks: it augments generic HID startup with one device-specific initialization transaction and a custom input mapping hook. Risks are hardcoded usage IDs (`0x68`-`0x6c`), hardcoded buffer contents, and dependence on the “third device as mouse” enumeration convention.

Study notes: this file shows the split between `input_mapping` for semantic key translation and `probe` for out-of-band device configuration.
