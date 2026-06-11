# Research: sources/bpf-next/drivers/hid/surface-hid/Kconfig

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/Kconfig`
Purpose: build-time configuration for Surface System Aggregator Module HID transport drivers.

Important symbols/configuration: `SURFACE_HID`, `SURFACE_KBD`, and hidden/common `SURFACE_HID_CORE`. `SURFACE_HID` depends on `SURFACE_AGGREGATOR_REGISTRY`; `SURFACE_KBD` only selects the core.

Dependencies: Kconfig dependencies on Surface Aggregator subsystems.

Integration role: splits modern SSAM-integrated HID transport (`surface_hid`) from legacy keyboard transport (`surface_kbd`) while sharing a common core object.

Risks: `SURFACE_KBD` lacks the explicit dependency on `SURFACE_AGGREGATOR_REGISTRY` seen for `SURFACE_HID`; that may be intentional because it uses a platform device binding path instead of registry-driven SSAM devices.

Study notes: the help text documents the product split well: newer devices use generic HID transport, Surface Laptop 1/2 keyboard uses the legacy KBD transport.
