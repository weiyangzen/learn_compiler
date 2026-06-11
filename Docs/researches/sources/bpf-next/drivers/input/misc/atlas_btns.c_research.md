# Research: sources/bpf-next/drivers/input/misc/atlas_btns.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/atlas_btns.c`
- Purpose: ACPI opregion-backed button driver for Atlas wallmount touchscreens.
- Important symbols: address-space handler `acpi_atlas_button_handler()`, opregion setup callback, global `atlas_keymap[]`, and single global `input_dev`.
- Dependencies: ACPI platform device, input subsystem.
- Integration role: registers an ACPI address-space handler for region `0x81`; on ACPI writes, decodes key index from the low address bits and reports F1-F9 key events with `MSC_SCAN`.
- Risks: uses global `input_dev`/`atlas_keymap` rather than per-device storage; unexpected non-write accesses only log warnings.
- Study notes: the driver is event-driven by AML/firmware writes rather than polling or IRQs.
