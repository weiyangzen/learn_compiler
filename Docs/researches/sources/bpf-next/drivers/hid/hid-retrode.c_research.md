# Research: sources/bpf-next/drivers/hid/hid-retrode.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-retrode.c`
Purpose: names the multiple logical inputs exposed by the Retrode 2 adapter and forces multi-input splitting for controller ports. It distinguishes SNES mouse, SNES/N64, and Mega Drive ports by report ID.

Important symbols/configuration: `retrode_input_configured()` uses `hi->report->field[0]->report->id` to choose a suffix and optional numbering, then assigns `hi->input->name`; `retrode_probe()` sets `HID_QUIRK_MULTI_INPUT`, parses, and starts HID. Dependencies are HID input configuration callbacks and devm string allocation.

Integration role and risks: it relies on generic HID parsing but improves device identity for each spawned input node. Risks are assumptions that `field[0]` exists and that report IDs stay stable across firmware/extensions.

Study notes: this is a clean example of customizing user-visible input naming without changing event semantics.
