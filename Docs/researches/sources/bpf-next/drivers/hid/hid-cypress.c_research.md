# Research: sources/bpf-next/drivers/hid/hid-cypress.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-cypress.c`
- Purpose / integration: quirk driver for selected Cypress devices, fixing broken report descriptors and emulating a second mouse wheel mode for one device family.
- Important symbols / dependencies: `CP_RDESC_SWAPPED_MIN_MAX`, `CP_2WHEEL_MOUSE_HACK`, and `VA_INVAL_LOGICAL_BOUNDARY` are stored in `driver_data`; `cp_report_fixup()` dispatches to descriptor patchers, `cp_input_mapped()` adds `REL_HWHEEL`, and `cp_event()` toggles/uses `CP_2WHEEL_MOUSE_HACK_ON`.
- Risks: report fixups depend on simple byte-pattern matches and descriptor sizes; `hid_set_drvdata()` is used as a mutable quirk bitfield rather than a pointer, so later state changes share the same storage.
- Study notes: the most interesting path is the mouse hack: usage `0x00090005` acts like a mode bit, and while it is active, normal `REL_WHEEL` input is mirrored as `REL_HWHEEL`.
