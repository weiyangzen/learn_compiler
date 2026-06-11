# Research: sources/bpf-next/drivers/hid/surface-hid/Makefile

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/Makefile`
Purpose: object wiring for the Surface HID transport drivers.

Important symbols/configuration: `surface_hid_core.o` under `CONFIG_SURFACE_HID_CORE`, `surface_hid.o` under `CONFIG_SURFACE_HID`, and `surface_kbd.o` under `CONFIG_SURFACE_KBD`.

Dependencies: direct mapping from Kconfig symbols to compilation units.

Integration role: shows the intended layering: both transport-specific drivers depend on the shared core object.

Risks: none beyond standard object selection.

Study notes: useful for confirming that `surface_hid_core` is not standalone user-selectable even though it builds as a tristate.
